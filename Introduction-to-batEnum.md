##Introduction
This page was dedicated to the module batEnum (Enum), which is widely used for two purposes: 
1. as a bridge for different data structures to exchange data
2. efficiently for most one-pass algorithms(there are more algorithms can be linearized than what you expect).  
For powerfulness, It's no more powerful than LazyList, but runs faster, and for most times it's destructive, which means it does not cache he result. But it has a clone function to make the enum sequence clone able, which makes the two enums branch, (clone forces the enum to cache the result and also makes the implementation very tricky ). 
To understand the page, the basic understanding of LazyList is required.

##The fundamental stuff

```ocaml    
type 'a t= {
mutable count : unit -> int ;
mutable next : unit -> 'a;
mutable clone : unit -> 'a t; 
mutable fast : bool;
}
``` 
the field fast indicates whether the count can be done in O(1) time.
that all the fields are mutable is important, since they may all be changed, we will see later.

### Basic Functions (from basic to high level)
```ocaml
of_enum, enum : 'a Enum.t -> 'a Enum.t 
(*time: O(1), Trivial, provided for a uniform interface *)

make : 
next:(unit -> 'a) -> count:(unit-> int)-> clone:(unit -> 'a t)-> 'a t
(*time: O(1), Trivial, just fill the field of 'a t, fast default to true,
 an auxiliary function *)

force : 'a t -> unit 
(*time: O(n), Important, cache the enumeration to a strict list, if the list
is very long, then probably the memory will be used up. However, after you
force a list, the clone, count, next, operations is very cheap, since they
already has the whole list in the memory.
if no clone is operated on this enum later, and you enumerate the list again, 
the memory will be reclaimed. Otherwise when clone is invoked after force, you
may be careful to avoid memory leak, this is also quite common in Haskell
*)
type 'a _mut_list = {hd :'a ; mutable tl : 'a _mut_list}
(*This type is mainly for generating a list from head to tail without recursion, and for one pass, it uses compiler trick *)
let force t = 
  let rec clone enum count = 
      (*here the enum is 'a list ref, count is of type int 
       clone is a function clone the state of 'a list ref content, and               
      its length is known,  since it already has the whole list, this function
  is O(1), and did not allocate space any more, and fast is true. its clone
      field is also easy to define.
      *)
     let enum = ref !enum and count = ref !count in 
     {
       count = (fun () -> !count );
       next = (fun () -> match !enum with 
                              |[] -> raise No_more_elements
                              |h::t -> decr count ; enum := t ; h );
       clone = (fun () -> let enum = ref !enum and count = ref !count in 
                          clone enum count );
       fast = true ;}
  in 
  let count = ref 0 in 
  let _empty = Obj.magic [] in 
  let rec loop dst = 
      (* we will invoke 
         enum = {hd=t.next (); tl = _empty}
         loop !enum ;
         so this function will enumerate the t, 
         and fill all the data in enum,
         then we use (Obj.magic enum) to force enum to a list.
         If we did not use Obj.magic, we get the elements to from the front to
         end, and will reverse it, more time consuming
      *)
      let x = {hd = t.next (); tl = _empty } in 
      incr count; 
      dst.tl <- x;
      loop x 
  in 
  let enum = ref _empty in 
    (try 
      enum := {hd = t.next (); tl = _empty };
      incr count;
      loop !enum 
     with No_more_elements -> ());
   let tc = clone (Obj.magic enum) count in 
      (*here we replace t with tc*)
      t.clone <- tc.clone;
      t.next  <- tc.next;
      t.count <- tc.count;
      t.fast <- true
```                                                            

