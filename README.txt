# Vigenère Cipher (C++)

A command-line tool written in C++ that encrypts and decrypts text using the Vigenère cipher.

## About

This project is part of my C++ training. While learning about ciphers and encryption, I remembered solving puzzles and decrypting messages with my scout troop as a teenager. That inspired me to combine my interests in puzzle solving with my growing interest in programming.

This is my first C++ project, and alongside my HomeLab project my first GitHub project. I am deliberately implementing my own approach first, then comparing it with standard solutions.


## What is the Vigenère Cipher?

The Vigenère Cipher is a polyalphabetic substitution cipher: each letter of the message gets shifted by a different amount, which is determined by a repeating key (the password).

This hides the letter frequencies that make simple ciphers easy to break.

To encrypt a message, take the row of the key letter and the column of the message letter:


```
   | A B C D E F G H I J K L M N O P Q R S T U V W X Y Z
---+----------------------------------------------------
 A | A B C D E F G H I J K L M N O P Q R S T U V W X Y Z
 B | B C D E F G H I J K L M N O P Q R S T U V W X Y Z A
 C | C D E F G H I J K L M N O P Q R S T U V W X Y Z A B
 D | D E F G H I J K L M N O P Q R S T U V W X Y Z A B C
 E | E F G H I J K L M N O P Q R S T U V W X Y Z A B C D
 F | F G H I J K L M N O P Q R S T U V W X Y Z A B C D E
 G | G H I J K L M N O P Q R S T U V W X Y Z A B C D E F
 H | H I J K L M N O P Q R S T U V W X Y Z A B C D E F G
 I | I J K L M N O P Q R S T U V W X Y Z A B C D E F G H
 J | J K L M N O P Q R S T U V W X Y Z A B C D E F G H I
 K | K L M N O P Q R S T U V W X Y Z A B C D E F G H I J
 L | L M N O P Q R S T U V W X Y Z A B C D E F G H I J K
 M | M N O P Q R S T U V W X Y Z A B C D E F G H I J K L
 N | N O P Q R S T U V W X Y Z A B C D E F G H I J K L M
 O | O P Q R S T U V W X Y Z A B C D E F G H I J K L M N
 P | P Q R S T U V W X Y Z A B C D E F G H I J K L M N O
 Q | Q R S T U V W X Y Z A B C D E F G H I J K L M N O P
 R | R S T U V W X Y Z A B C D E F G H I J K L M N O P Q
 S | S T U V W X Y Z A B C D E F G H I J K L M N O P Q R
 T | T U V W X Y Z A B C D E F G H I J K L M N O P Q R S
 U | U V W X Y Z A B C D E F G H I J K L M N O P Q R S T
 V | V W X Y Z A B C D E F G H I J K L M N O P Q R S T U
 W | W X Y Z A B C D E F G H I J K L M N O P Q R S T U V
 X | X Y Z A B C D E F G H I J K L M N O P Q R S T U V W
 Y | Y Z A B C D E F G H I J K L M N O P Q R S T U V W X
 Z | Z A B C D E F G H I J K L M N O P Q R S T U V W X Y
```

**Example:**

```
Message: H E L L O
Key:     K E Y K E     (The key repeats)
Result:  R I J V S
```

## Features

- [ ] Encrypt a message with a key
- [ ] Decrypt a message with a key
- [ ] Handle lowercase letters, spaces and punctuation
- [ ] Read from and write to files
- [ ] Automatically crack a message without the key 


## Build & run

Developed with Red Panda C++ (MinGW-w64). From the command line:

```
g++ -std=c++20 main.cpp -o vigenere
```

## Project Status

In progress: 

Planning Phase - ongoing



## Disclaimer

The Vigenère cipher is not secure by modern standards. This project is for learning purposes only.
