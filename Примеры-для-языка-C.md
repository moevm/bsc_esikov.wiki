# Содержание

1. [Директива #include](#directive)
2. [Комментарии](#comment)
3. [Добавление или удаление пробельных символов](#space)
4. [Изменение названий переменных и вызываемых функций](#rename)
5. [Определение функции](#func)
6. [Фигурные скобки](#brace)

## Директива #include <a name = "directive">

Все директивы `#include` полностью игнорируются в ходе работы.

```c
#include <stdio.h>
#include "my_file.h"

int main() {
    printf("Hello world! \n");
    return 0;
}
```

Токенизированное представление файла:

| Токен | Код |
|:---:|:---:|
| FUNC  | int main() |
| {  | { |
| CALL  | printf("Hello world! \n"); |
| RETURN | return 0; |
| } | } |

## Комментарии <a name = "comment">

Все комментарии полностью игнорируются в ходе работы.

```c
#include <stdio.h>

// start program
int main() {
    printf("Hello world! \n");
    /* 
    end program
    */
    return 0;
}
```

Токенизированное представление файла:

| Токен | Код |
|:---:|:---:|
| FUNC  | int main() |
| {  | { |
| CALL  | printf("Hello world! \n"); |
| RETURN | return 0; |
| } | } |

## Добавление или удаление пробельных символов <a name = "space">

Наличие дополнительных пробелов, а также полное их отсутствие не влияет на результат работы.
Например, следующие файлы имеют одинаковое токенизированное представление.

```c
#include <stdio.h>


      int main()      {
printf(  "Hello world! \n"   ) ;
                                  return      0           ;
                 
              }
```

```c
#include<stdio.h>
int main(){printf("Hello world! \n");return 0;}
```

Токенизированное представление файлов:

| Токен | Код |
|:---:|:---:|
| FUNC  | int main() |
| {  | { |
| CALL  | printf("Hello world! \n"); |
| RETURN | return 0; |
| } | } |

## Изменение названий переменных и вызываемых функций <a name = "rename">

Все имена переменных и вызываемых функций, а также передаваемые при вызове аргументы полностью игнорируются в ходе работы.

```c
#include <stdio.h>

int main() {
    int x = 10;
    printf("%d", x);
    return 0;
}
```

Токенизированное представление файла:

| Токен | Код |
|:---:|:---:|
| FUNC  | int main() |
| {  | { |
| INT  | int x |
| ASSIGN  | = 10; |
| CALL  | printf("%d", x); |
| RETURN | return 0; |
| } | } |

```c
#include <stdio.h>
#include "my_printf.h"

int main() {
    int value = 10;
    my_printf("%d", value);
    return 0;
}
```

Токенизированное представление файла:

| Токен | Код |
|:---:|:---:|
| FUNC  | int main() |
| {  | { |
| INT  | int value |
| ASSIGN  | = 10; |
| CALL  | my_printf("%d", value); |
| RETURN | return 0; |
| } | } |

## Определение функции <a name = "func">

При определении функции игнорируется её название, тип возвращаемого значения, тип и имя параметров, количество параметров.

```c
#include <stdio.h>

int func(int number) {
    return number + 10;
}
```

Токенизированное представление файла:

| Токен | Код |
|:---:|:---:|
| FUNC  | int func(int number) |
| {  | { |
| RETURN  | return number + 10; |
| MATH  | number + 10; |
| } | } |


```c
#include <stdio.h>

double func(double x, int hash) {
    return x + 10.0;
}
```

Токенизированное представление файла:

| Токен | Код |
|:---:|:---:|
| FUNC  | double func(double x, int hash) |
| {  | { |
| RETURN  | return x + 10.0; |
| MATH  | x + 10.0; |
| } | } |

## Фигурные скобки <a name = "brace">

Наличие/отсутствие фигурных скобок может визуально сделать программы непохожими, а их игнорирование при токенизации увеличит число ложных выявлений схожести программ.
Для решения этих проблем фигурные скобки считаются полноценными токенами, а при их отсутствии они добавляются после операторов `if`, `else`, `for`, `while`, `do`, `case`, `default`.
Например, следующие файлы имеют одинаковое токенизированное представление.

```c
#include<stdio.h>

int main()
{
    do
        printf("Hello world! \n");
    while (0 > 1);
    return 0;
}
```

```c
#include<stdio.h>

int main()
{
    do {
        printf("Hello world! \n");
    }
    while (0 > 1);
    return 0;
}
```

Токенизированное представление файлов:

| Токен | Код |
|:---:|:---:|
| FUNC  | int main() |
| {  | { |
| CYCLE  | do |
| {  | { |
| CALL  | printf("Hello world! \n"); |
| } | } |
| RETURN | return 0; |
| } | } |