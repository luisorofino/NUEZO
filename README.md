# NUEZO

A small programming language that compiles to **WebAssembly**, with its compiler written in Java. It takes ideas from C++, Java and Python.

[En español](README.es.md) · [Language reference (PDF, in Spanish)](NUEZO.pdf)

```
<<FACTORIAL OF THE FIRST 10 NUMBERS>>

define znum N := 10;

znum fact(znum x){
	if(x == 1){
		return 1;
	}
	return (fact(x - 1) * x);
}

znum engine(){
	for(znum i:= 1; i <= N; i+:= 1){
		zWrite(fact(i));
	}
	return 0;
}
```

Every program starts at `engine`, and comments go between `<<` and `>>`.

## The language

| | |
|---|---|
| **Basic types** | `znum` (integers), `rnum` (real numbers), `state` (`on` or `off`) |
| **Arrays** | `znum chain (4,5) table;` with any number of dimensions |
| **Structs** | `block`, with default values for the fields |
| **Pointers** | `dir`, with `new`, `delete`, `&x` (address) and `_p` (value) |
| **Control flow** | `if` / `elif` / `else`, `while`, `for`, `for each` |
| **Functions** | Recursion, parameters by value or by reference (`&`), and `silent` for those that return nothing |

## How the compiler works

```
program.txt -> lexer -> parser -> syntax tree -> binding -> type checking -> codigo.wat -> codigo.wasm
              (JFlex)   (CUP)                                                      (wat2wasm)
```

| Step | Where |
|---|---|
| Lexer | `lexico.l` |
| Grammar | `ConstructorAST.cup` |
| Syntax tree, binding, types and code generation | `ast/`: each kind of node knows how to do its own part |
| Runtime code added to every program | `generacion/` |

All these paths are inside [`NUEZO/constructorASTCUP`](NUEZO/constructorASTCUP).

## Running it

You need a JDK, [CUP 0.11b](https://central.sonatype.com/artifact/com.github.vbmacher/java-cup) and `wat2wasm`, from [WABT](https://github.com/WebAssembly/wabt). The last two aren't in this repository. Inside `NUEZO/constructorASTCUP`:

1. Save CUP's jar as `cup.jar`.
2. Put `wat2wasm` in `generacion/`, for example with `ln -s "$(which wat2wasm)" generacion/wat2wasm`.
3. Build the compiler, and then compile an example:

```bash
bash compilar.sh
bash structs.sh
```

The other examples are `arrays`, `punteros` (pointers), `recursion` and `suma` (reads five numbers and adds them up).

The result is `codigo.wasm`. To run it with Node.js, save this as `run.mjs`:

```js
import fs from 'node:fs'

const input = process.argv.slice(3).map(Number)
const runtime = {
  print: (value) => console.log(value),
  read: () => input.shift(),
  exceptionHandler: (code) => { throw new Error(`NUEZO error ${code}`) },
}
await WebAssembly.instantiate(fs.readFileSync(process.argv[2]), { runtime })
```

```bash
node run.mjs codigo.wasm
```

Numbers for `zRead` go after the file name. The last number printed is the one that `engine` returns. The repository includes the `codigo.wasm` of the structs example, so you can try this without building anything: it prints `10`, `35` and `0`.

## Authors

[Daniel Casquero](https://github.com/DanielCP444) and [Luis Orofino](https://github.com/luisorofino), for the Language Processors course at Universidad Complutense de Madrid (2025).

[MIT licence](LICENSE)
