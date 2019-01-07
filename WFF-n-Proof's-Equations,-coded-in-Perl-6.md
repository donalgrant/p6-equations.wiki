# P6-Equations, by David A. Imel, copyright 2019
This is the Rakudo Perl 6 version of Equations, a board game by WFF-n-Proof which I had previously coded in Perl 5.  Equations has been a little project for me for some years, as I am interested in teaching the computer how to play a game where it's not feasible to calculate all possible answers.  I am using this project as a vehicle for learning Perl 6.
## Structure
The top level has the executable _p6-equations.p6_, as well as the _lib_ folder with all the modules and the _t_ folder with the tests for the modules.
## Modules
### Globals
These are the utility and math routines used by all other modules.  _Globals.pm6_ makes use of the Perl 5 Algorithm::Combinatorics module.  I originally considered rewriting the routines from that module I needed (tuples, permutations, combinations), but it was actually very educational learning how to have Perl 6 code make use of existing Perl 5 modules.  In particular, there is a difference between the way Perl 5 handles arrays (scalar references) vs. Perl 6 arrays of containers.
### RPN
Early in the Perl 5 version of this project, I realized that a very convenient way to calculate all equations possible from a set (well, actually, a bag) of digits and operators was to represent the equation in its reverse-polish-notation form.  Since I grew up with HP calculators, this comes naturally to me anyway.  The RPN class represents an equation as a string in RPN format, and also evaluates to a numerical result, as well as to a Bag of digits and operators.  The module provides conversion utilities between RPN notation and AOS (traditional parenthesized expression) notation.
### Cube
The dice used in the Board game come in four colors.  Each die has six sides, and on each side is either a digit or an operator.  The different color dice have different mixes of operators and digits.  
All operators in Equations are "Binary / Infix" operators.  I.e., there is no such term as '-1'.  To represent that result, one forms the equation '0-1'.  The radical operator is represented here by the character '@'.  (I should probably be using the unicode symbol now with Perl 6.)  This operator, like the others is Binary, so the operation of taking the square root of 9 is '2@9'; the term '@9' on its own is meaningless. 
The Cube classes include methods for rolling and display the dice.
### Board
The Board in equations has a goal (which may be multi-digit, but may not contain operators -- at least in this version of the game) which is the number the players are trying to construct with their equations.  The game Board has three areas for cubes:  Forbidden, Permitted, and Required.
Cubes placed in the Forbidden area of the board are effectively removed from play.  However, only the cube itself is removed.  If another cube with the same digit or operator is in another part of the board, it may be used to construct the equation.
Cubes placed in the Permitted area of the board are available for use in equation-forming, but are not mandatory.
Cubes placed in the Required area must all be used in any equation used to construct the goal. 
The Board class using BagHash objects for each of these areas, as well as the cubes which are Unused -- not moved to one of the other areas yet.  The Board class provides methods for moving cubes, displaying the board, and identifying what possible goals may be chosen.
### Board_Solver
The computational core of the game is the Board_Solver class, which is created for a given Board and includes the _calculate_solutions_ method, as well as several other methods for evaluating the potential validity of a given RPN expression (equation) for achieving a Board's goal given its set of forbidden, permitted, and required cubes.  The Board_Solver object keeps a list of solutions it has obtained, as the _calculate_solutions_ method may be called specifying successively longer equation lengths.
### Player
The Player class has methods for choosing a goal given a Board, and for playing a turn (also given a Board).  The turn played can be manual (user is prompted for input), or automatic -- a computer-generated turn.  The Player also maintains its list of solutions so far.  These solutions can potentially be extended or modified in ways different than the Board_Solver _calculate_solutions_ would give on the entire Board. 