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
that all the fields are mutable is important, since they may all be changed, we will see later. when you invoke the count function, it may enumerate the whole list, but the current position in the list is kept.
the field clone is to make a clone object, the object and the clone will not
interfere with each other if the computation is pure. (a little like 'a Lazy.t)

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
(*This type is mainly for generating a list from head to tail 
 without recursion, and for one pass, it uses compiler trick *)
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

empty : unit -> 'a t 
(*time : o(1), Trivial. since it is mutable, its signature is 
unit -> 'a t, not like Set.empty : 'a Set.t, this makes me uncomfortable,
other ways to make a uniform interface?? *)

from : (unit -> 'a) -> 'a t 
(*time: o(1), next = f, fast =false, very important.*)
(*the clone is tricky, since we need to clone the state, one 
way is when clone is invoked, we force the list, and then clone
If we adopt his way, the clone will be O(n), and will cache the 
whole list.
(for internal
The other way is to make use of the lazy list. when we invoke the clone,
we use LazyList.from to build a lazy list (*this is trivial*), and LazyList.enum to hold the state. (the state consists of 'a LazyList.t ref).
LazyList.enum's next field is eval one step, and mutate the state, its count is (fun () -> force e; e.count ()), its fast field is false, its clone is just sharing the reference. 
(A bug here? batEnum use MicroLazyList.enum, its count is (fun () -> force e; e.count ()); then it will build a new list unnecessary. for example, if we 
have a, and let b = clone a; later invoke a.count, then b and a will hold two
list, this is quite unnecessary. I recommend to use batLazyList.enum
)
To conclude, the clone is o(1), but it change the record totally, fill the 
state with a LazyList.t ref.
The order of clone, count matters, when you count first you cache the whole list at once, and clone is cheap.
when you clone first, its state is kept via a lazy list's reference. 
I recommend to modify MicroLazyList.enum to make it pure when count invoked.
*)
let from f = 
   let e = {
      next = f;
      count = _dummy;
      clone = _dummy;
      fast = false} in 
   e.count <- (fun () -> force e; e.count ());
   e.clone <- (fun () -> 
               let e' = MicroLazyList.enum (MicroLazyList.from f) in 
                e.next <- e'.next ;
                e.clone <- e'.clone;
                e.count () <- (fun () -> force e ; e.count);
(*
here we use LazyList.enum (LazyList.from f) to keep the state of the closure f, and use the result to replace the previous enum totally. However, due to the previous bug, e.count<- e'.count is wrong, since when e.count is invoked,
it will force e', and will modify e' which will not be reflected on e, or else 
we could add one indirection e.fast <- (fun () -> e'.fast ()).

I think if in LazyList.enum the count function use batLazyList.enum's count then, the count is not destructive, the code will be more consistent. One defect is for LazyList.enum the state is 'a LazyList.t ref, and the fast will 
always be false whether or not the list is totally calculated, but I think it
does not matter.
*)
                e.fast <- e'.fast ;
                e.clone ());
  e

from2 : (unit -> 'a) -> (unit -> 'a t) -> 'a t
(*from2 provided next function, and clone function, fast is false, 
  e.count <- (fun () -> force e ; e.count ())
  This is the same as from, except that it provide a chance to customize the 
  clone function, it is useful, we will see it later
*)
```                                          

## High level function (based on previous functions)
```ocaml
init : int -> (int -> 'a) -> 'a t
(*time : o(1), based on from, fast is true, count is kept as a state, people from Haskell 
should notice that init n f, 
init 4 (fun _ -> init 3 identity) and init 4 (const (init 3 identity))
are quite different, since the block init 3 identity is a mutable, should not 
be shared. This is also true for Array.init, etc.
*)

get : 'a t -> 'a option 
(*time : o(1) trivial*)

push : 'a t -> 'a -> unit 
(*time : o(1). it add one element to the head 
use a state next_called = ref false to record.
its t.next is tricky, when you invoke t.next 
it will modify t.next,count,clone, 
this is quite common if you get used to it.
Some bug happend
*)
let push t e = 
  let rec make t = 
     let (fnext,fcount,fclone,next_called) = (t.next,t.count,t.clone,ref false) in 
     t.next <- (fun () -> 
           t.next <- (fun () -> next_called := true;
                      t.next <- fnext ;
                      t.count <- fcount;
                      t.clone <- fclone; e);
           t.count <- (fun () -> 
                let n = fcount () in 
                if !next_called then n else n+1);
            (* in fact, next_called is always false, otherwise this function
               is changed,
               some bugs
            *)
           t.clone <- (fun () -> 
                let tc = fclone () in 
                if not !next_called then make tc;
                tc);
    in make t 


```
how about add a flag to indicate which kind data structure is used to cache
the result                  

