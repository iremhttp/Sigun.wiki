## Contents
1. <a href="#start">Start-End Program</a>
2. <a href="#comment">Comment Lines</a>
3. <a href="#print">Print an Output</a>
4. <a href="#assign">Assignment Operator</a>
5. <a href="#arith">Arithmetic Operations</a>
6. <a href="#list">List</a>
7. <a href="#if">If-Else Statement</a>
8. <a href="#while">While Statement</a>
9. <a href="#for">For Statement</a>
10. <a href="#foreach">For Each Statement</a>
11. <a href="#func">Functions</a>

<a name='start'/>

## Start and End Program

In order to write code in the Sigun programming language, the code block must begin with the word "başla" which means _start_ and then the instructions must be sequenced. Following the completion of the necessary instructions, the code block is ended by using the word "bitir" which means _finish_ in Turkish to signify that the program is complete. 

```
başla
 ...
bitir
```
<a name='comment'/>

## Comment Lines

The "***" phrase allows users to place comments between code blocks without any difficulties using comment lines while writing code in the Sigun programming language. By using the three-star symbol specified, one or more lines can be added to the comment line as seen below, according to the user's request.

```
*** THIS IS
A NOTE ***
```

<a name='print'/>

## Print an Output

In the Sigun programming language, the term "yaz" is used to print an expression, which means the word _print_ in other programming languages that have English syntax. The expression to be printed is provided in parentheses after the "yaz" expression. The sentence is completed with a semicolon once all relevant phrases have been appropriately typed.

```
 yaz("Merhaba Dünya!");
```

<a name='assign'/>

## Assignment Operator

The simplest statement assignment operator in this language uses an indicator for the different data types when initializing. In other words, in the statement a is an Integer as follows: 
```
a = 5;
```
While in this statement a has a String value when the user writes the assignment operator like this:
```
a = "5";
```
<a name='arith'/>

## Arithmetic Operations 

The majority of arithmetic operations in programming languages are written in symbols and are largely universal. Because the Sigun language is primarily intended for young people who are unfamiliar with these existing symbols, utilizing words rather than symbols seems much more understandable when learning from scratch.

* bölümünden kalan → % 
* veya → || 
* ve → && 
* eşit → == 
* eşit değil → != 
* doğru/yanlış → boolean(True/False) 
 
While "equal" and "not equal" operations have verbal equivalents, they can also have mathematical symbol equivalents. In other words, the following lines are equal to each other.

```
b == 30;
b eşit 30;
```
or
```
b != 30;
b eşit değil 30;
```
<a name='list'/>

## List

For lists, we used the name "liste". Our lists are able to store more than one type of data and it is dynamic just like python list. This way we are hoping to create a list more like a basket where every type can enter, pop, and be used in different variations of an algorithm. To create a list in the Sigun Programming Language, the keyword "liste" must be written and between the parentheses, the items of that list should be listed as below:
```
filmler = liste ("Soul", "Sindirella", "Mulan", "Mega Zeka", "Rapunzel", "Moana", "Zootopia", "Arabalar");
```
If the user would like to create an empty list, it would be enough to just leaving the area between parentheses empty as follows:
```
deneme = liste ();
```
Adding new items to lists, deleting elements, specifically reaching an element, reaching the length of the list, updating the list, and emptying the list are all functionalities that could be used in Sigun Programming Language.

First of all, to add an item into the liste users need to write a command that has a structure like "... listesine ... ekle". In the blank spaces, the user should write the name of the list they want to add an item and in the second blank, they need to write the element they would like to add just like in the example below:
```
*** Adding an element to the list ***
x = "Frozen";
filmler listesine x ekle;
```

When the user wants to delete a specific item in the list, they need to use the keyword "sil" just like in the example.
```
*** Removing an item and getting the number of the item in the list ***
silinecek = "Arabalar";
siraNo = filmler listesindeki silinecek elemanının sırası;
filmler listesindeki siraNo. elemanı sil;
```
To get the length of a previously created list, use the expression "... listesinin uzunluğu" In the blank area in this statement, write the name of the list whose length is to be received.
```
*** Displaying the length of the list ***
yaz(filmler listesinin uzunluğu);
```
To entirely clear a previously created and edited list, simply type "temizle" as seen in the example below.
```
*** Clear the list ***
filmler listesini temizle;
yaz(filmler);
```
<a name='if'/>

## If-Else Statement

The if in the if-else statement is represented as "Eğer". This word will be written at the beginning of the statement since it does not violate Turkish grammar order and is casually used this way. Then we get the required condition and at the end write "ise" to start the body of the if statement. To add another if statement to the relevant upper one, the use of "ya da" is needed. The same process as after "Eğer" will be used here, and if required to end with an else statement, "değil ise" is used.
```
eğer (condition) ise 
*** if statement body *** 
ya da (condition) ise
*** if else statement body ***
değil ise
*** else statement body ***
```
The if-else statement's overall structure is given above. If a real-world example of this statement is requested, the following code block in the Sigun programming language briefly shows the if-else structure.
```
yas=21;
eğer (yas>=18) ise {
    yaz("Araba ve motosiklet ehliyeti alabilirsiniz");
}
ya da (yas>=16) ise {
    yaz("Motosiklet ehliyeti alabilirsiniz");
}
 değil ise {
    yaz("Hiçbir ehliyet alamazsınız");
};
```
<a name='while'/>

## While Statement
In order to be compatible with the Turkish language structure, the condition part of the while statement comes first, then the statement. To be able to write a while loop, the users should use "... olduğu sürece" structure and write the condition they would like to use in the blank area in the structure. For example:
```
*** An example that uses list and while together ***
filmler = liste ("Soul", "Sindirella", "Mulan", "Mega Zeka", "Rapunzel", "Moana", "Zootopia", "Arabalar");
a=1;
(a==1) olduğu sürece{
    komut = "ekle";
    eğer (komut == "yazdir") ise {
        yaz(filmler);
    }
    ya da (komut == "ekle") ise {
        eklenecek = "Frozen";
        filmler listesine eklenecek ekle;
        yaz(filmler);
    }
    ya da (komut == "sil") ise{
        silinecek = "Soul";
        siraNo = filmler listesindeki silinecek elemanının sırası;
        filmler listesindeki siraNo. elemanı sil;
        yaz(filmler);

    }
     değil ise {
        yaz("geçersiz bir komut girdiniz");
    };
};

```
<a name='for'/>

## For Statement

A normal "for" statement needs three statements to execute: 
* The first statement is executed before the execution of the code block and assigns a value to a variable.
* The second statement defines the condition.
* The third and final statement is executed every time after the code block has been executed once.
To adjust these to our language, the variable that keeps the counter will be written first, and after that, the word "değişkeni" will be written to keep the order. Then the boundaries will be written and at the end the variable’s situation at the end of each iteration. This situation could either be "artarken" meaning increasing, or "azalırken" meaning decreasing.
```
toplam=0;
x değişkeni 1 ile 10 arasında 1 artarken {
    toplam = toplam + x;
};
yaz("1'den 10'a kadar olan sayıların toplamı:");
yaz(toplam);
```
<a name='foreach'/>

## For Each Statement

To be able to write a code that uses for-each in it, the structure should be like this: "... içindeki her ... değeri için" then the for-each statement body should be written. The user should provide the name of the list they want to loop over in the first space. In order to better understand the use of for-each, the following sample code can be examined. 
```
L =  liste (3,7,40,5,2,4,3,77);
toplam = 0;
L içindeki her i değeri için{
    yaz(i);
    toplam=toplam+i;
};
yaz(toplam);
```
<a name='func'/>

## Functions

The usage of the term "işi" is the most significant element when creating a function in the Sigun programming language. The following is the general structure used during function definition: "... ile ... işi". After using the structure, the function body should be implemented. Considering the function definition structure, it is necessary to sort the parameters that will be assigned a value to the first space later by separating them with commas. The function name must be placed in the second space, which is in the field right before the "işi" keyword, so that it may be called afterwards.
```
a, b ile topla işi{
    topla = a + b;
    yaz(topla);
}
3,4 ile topla;

```
The "topla" function is defined in the sample code above, and it makes summation and prints the arguments a and b. Thanks to the numbers written after and the function name following the numbers, the numbers are placed in the place of the parameters in the "topla" function and a result is obtained according to it.
Except for the example above, there is more than one way to define a function in the Sigun programming language. There is also a structure as follows, in which the function's result can be called and returned by using the "çağır" keyword while calling the function after defining it.
```
a ile karesini_bul işi {
  sonuc = a*a;
  sonuc döndür;
};
kare = çağır 4 ile karesini_bul;
yaz(kare);
```
