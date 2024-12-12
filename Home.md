# Magic-Cypher

Magic-Cypher is a Java-based encryption tool that utilizes the structure of magic squares to produce a ciphered text. It can accept String and File inputs making it versatile.

Definitions: 
* Magic Square: A magic square is a two-dimensional array of integers containing the numbers 1 through N^2 such that the sum of any row, column, or two diagonals equals the same number, the magic constant. 
* Magic Constant: The magic constant is given by the formula N*(N^2+1)/2, where N is the order of the square.
* Order: The order of a magic square is the number of rows and columns of the square. 

Magic Squares are divided into 3 general categories based on their order: Odd, DoublyEven, and SinglyEven. 

* A Singly Even Magic Square is one whose order is a singly even number, a number divisible by 2 but not by 4.
* A Doubly Even Magic Square is one whose order is a doubly even number, a number divisible by 4.
* An Odd Magic Square is one whose order is an odd number. 

Magic-Cypher is comprised of one parent class MagicCypher, and has three children classes: SinglyEvenMagicCypher, DoubyEvenMagicCypher, and OddMagicCypher. Each of the child classes manages the cipher logic corresponding to their order. The MagicCypher class manages data input, and child object creation based on input size. This design was implemented to achieve a straightforward API. The user doesn't need to determine which cipher logic to use because the parent class delegates this task to it's children. 

API demo:

`MagicCypher myCipher = new MagicCypher;
myCipher.encryptMessage("password: kL395Qajbah");
`
