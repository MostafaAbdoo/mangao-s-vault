#### Lab 5
```
domains
point = pnt(integer, integer)
shape = rect(point, point)
predicates
area(shape, integer)
clauses
area(rect(pnt(X1,Y1),pnt(X2,Y2)),A):-
W = abs(X1 - X2),
H = abs(Y1 - Y2),
A = W * H.
goal
area(rect(pnt(3,3),pnt(5,5)),A).
```
#### Lab 6-7
```
domains
ilist = integer*
iilist = ilist*
------------------------------
// find length of a list
domains
ilist= integer*
predicates
len(ilist,integer)
clauses
len([],0):-!.
len([_|T],Y):-
len(T,Z),
Y = Z + 1.
goal
len([1,2,2,3],Y).

// or
domains
ilist= integer*
predicates
len(ilist,integer)
len_aux(ilist,integer,integer)
clauses
len(L,X):- len_aux(L,X,0).
len_aux([],X,X).
len_aux([_|T],X,Acc):-
Nacc = Acc + 1,
len_aux(T,X,Nacc).
goal
len([1,2,2,2],Y).
// sum? replace 1 with H
// avg(L,X):- sum(L,Y), len(L,P), X = Y/P. 

// add to first of the list
predicates
add_first(integer, ilist, ilist)
clauses
add_first(H,L,[H|L]).

// add to the tail
add_last(X,[],[X]).
add_last(X,[H|T],[H|T1]):-add_last(X, T, T1).

// get last
get_last([X],X).
get_last([_|T],X):- get_last(T,X).

//max in a list
max([H|T],X):- max_aux(T,X,H).
max_aux([],X,X).
max_aux([H|T],X,Max):-
H>=Max,!, 
max_aux(T,X,H).
max_aux([H|T],X,Max):-
H<Max, 
max_aux(T,X,Max).
//or
max([H],H).
max([H|T],X):-
max(T,X1),
X1>=H,
X = X1, !.
max([H|_],X):-
X = H.

// devide into to lists
divide([],[],[]).
divide([H|T],[H|T1], N):- H>=0, divide(T,T1,N), !.
divide([H|T], P, [H|T1]):- divide(T,P,T1).

// delete first occurnce of an element
delete(_,[],[]).
delete(X,[X|T],T):-!.
delete(X,[H|T],[H|L]):- delete(X,T,L).

//delete all occurences
delete(_,[],[]).
delete(X,[X|T],T1):-delete(X,T,T1), !.
delete(X,[H|T],[H|T1]):- delete(X,T,T1).

// append two lists
append([],L2,L2).
append([H|T],L2,[H|T1]):- append(T,L2,T1).
// all of the following are written after the above code
// Insert an element at the end of a list using append
add_last(L1,X,L2):-  append(L1,[X],L2).
//Find the last two element of a list.
find_last(L,X1,X2):-append( _,[X1,X2],L).
// Find predecessor and successor elements for a given element in a list.
preSucc(X,L,X1,X2):-append(_,[X1,X,X2|_],L).
// Get the reverse of a list
reverse([],[]).
reverse([H|T],RL):-   reverse(T,RT),append(RT,[H],RL).
// exchange First and Last elements in a list using append.
swap([X], [X]).
swap([], []).
swap(A, B) :- append([First | Mid], [Last], A), append([Last | Mid], [First], B).
// splits a given list at a  given number C.
Split(L, X, L1, [X], L2):- append(L1, [X|L2], L).
```
#### Lab 8
```
- `asserta(...)` = add fact at beginning
- `assertz(...)` = add fact at end
- `assert(...)` = insert (generally used to add)
- `retract(...)` = remove one matching fact
- `retractall(...)` = remove all matching facts
  
//
database - students
    student(integer, symbol, integer, symbol)

predicates
    nondeterm process
    nondeterm perform(char)
    loadStudents
    saveStudents

clauses
    % Load saved records if the file exists
    loadStudents :-
        existfile("d:\\Studs.txt"),
        consult("d:\\Studs.txt", students).
    loadStudents.

    % Save current records to file
    saveStudents :-
        save("d:\\Studs.txt", students).

    % Add a new student
    perform('a') :-
        write("Enter student Id: "), readint(A),
        not(student(A, _, _, _)),
        write("Enter student name: "), readln(B),
        write("Enter student Age: "), readint(C),
        write("Enter Address: "), readln(D),
        asserta(student(A, B, C, D)).
    perform('a') :-
        write("Student already exist\n").

    % Delete a student
    perform('d') :-
        write("Enter student Id: "), readint(A),
        retract(student(A, _, _, _)).
    perform('d') :-
        write("Student not exist\n").

    % Update a student's age and address
    perform('u') :-
        write("Enter student Id: "), readint(A),
        retract(student(A, B, _, _)),
        write("Enter student Age: "), readint(C),
        write("Enter Address: "), readln(D),
        asserta(student(A, B, C, D)).
    perform('u') :-
        write("Student not exist\n").

    % View all students
    perform('v') :-
        write(" id\t name\t Age\t address\n"),
        student(A, B, C, D),
        write(A, "\t", B, "\t", C, "\t", D), nl,
        fail.
    perform('v').

    % Main menu loop (enter any other key, e.g., 'q', to exit and save)
    process :-
        write("Add(a), View(v), Delete(d), Update(u), Exit(any other key): "),
        readchar(X), write(X), nl,
        perform(X),
        process.
    process.

goal
    loadStudents,
    process,
    saveStudents.
```