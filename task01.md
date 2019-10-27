# task01
```
#include <cstdio>

char* toUpper(char* input) {
	// TO DO
}

int main() {
	char input[] = "Hello, World!";
	puts(toUpper(input)); // should print HELLO, WORLD!
}
```

Here you are supposed to write the body of `toUpper()` function. Common misunderstandings are:

- **don't** change the [function prototype](https://en.wikipedia.org/wiki/Function_prototype)
- **don't** add anything to `main`
- you **may** change the `main::input` contents
- you **may** use [toupper](http://www.cplusplus.com/reference/cctype/toupper/)
- `toUpper()` **must** return the uppercase string, so the `puts` in `main` can display it correctly
- `toUpper()` **must not** write anything to standard output