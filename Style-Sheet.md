# Stylesheet

This document is the style guide of the photopobre's project

[1. Declarations](#1-declarations)  
[2. Indentation](#2-indentation)  
[3. Scope](#3-scope)  
[4. Whitespaces](#4-whitespaces)  
[5. Lines](#5-lines)
[6. Statements](#5-lines)  
[7. Exceptions](#6-exceptions)  
[8. Comments](#7-comments)  
[9. Documentation](#8-documentation)  
[10. Good habits](#9-good-habits)  

## 1. Declarations

### Class Name

Each initial letter of each word should be uppercase. In case of a compound name, the words should be together without underscore between them.  

##### Wrong

```C
class lenna_sepia {

}
```

```C
class button {

}
```

##### Right
```C
class LennaSepia {

}
```

```C
class Button {

}
```

### Functions and Variables

Variables and functions names should be lowercase with underscores between words.

##### Wrong

```C
float calculaMediaImgPixel() {
    ...
}
```
```C


```C
int pixelCalculator;
```

```C
int pixelcalculator;
```

##### Right

```C
float calcula_media_img_pixel() {
    ...
}
```

```C
int pixel_calculator
```

## 2. Indentation

Use 4 spaces per indentation level.

##### Wrong

```C

float calcula_media_img_pixel(Image img, int i, int j){

int media = 0;
media = (img.pixel[i][j][0] + img.pixel[i][j][1] + img.pixel[i][j][2]) / 3;
return media;   

}
```

##### Right
```C

float calcula_media_img_pixel(Image img, int i, int j){

    int media = 0;
    media = (img.pixel[i][j][0] + img.pixel[i][j][1] + img.pixel[i][j][2]) / 3;
    return media;   
}
```

## 3. Scope

### Braces

When start a new code block use braces for emulating pure blocks.The opening brace must appear on the same line of the structure who contains it, separated by one whitespace after its end. The closing brace must appear on the line after the block end.

##### Wrong
```C
int mult(int a, int b)
{
    return a * b;
}
```

```C
int mult(int a, int b){}
```

```C
int mult(int a, int b){
    return a * b;
}
```

##### Right

```C
int mult(int a, int b) {
    return a * b;
}
```

### Code blocks

When starting a new code block, braces must be used to delimit it.

##### Wrong

```C
if(a > b)
    return b;
else
    return a;
  
```

```C
if(a > b) return b;
```

##### Right

```C
if(a > b){
    return b;
}else{
    return a;
}
```

## 4. Comments

All comments should follow the following practices:

  1. Comments should be complete sentences
  1. All comments must have a blank line before and after
  1. Comments must have a maximum of 80 characters per line
  1. All comments must be idented with the code
  1. All comments must begin with first letter capitalized
  1. All comments must be written in English
  1. Single line comments must be written with // (space) (comment)
  1. Block comments - two or more lines - shoul    d begin */* * followed the comment and closed with     * */* in new line. The content of the comment sho    uld be idented in relation to bookmarks /* */.

##### Wrong

```C

// print type of image    
printf("P3\n");
```

```C
//[width][height][rgb]
//* 0 -> r
//* 1 -> g
//* 2 -> b 
```


##### Right

```C
// Print type of image    
printf("P3\n");
```

```C
 /* *[width][height][rgb]
    * 0 -> r
    * 1 -> g
    * 2 -> b
*/


## 5. Good habits

This section aims describe good habits that should be adopted on a daily basis in programmer routine for the purpose of generate code safe, clean and principally easy to maintain.

* Follow the style sheet;
* Prioritize clarity rather than conciseness:
* Prioritize simple resolutions;
* Reduce scope
* as comments in the c language


