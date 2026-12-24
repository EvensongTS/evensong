# Evensong

Evensong is a native TypeScript compiler written in TypeScript. It turns the programs you run with Node.js into native executables. It began as a fork of [scriptc](https://github.com/vercel-labs/scriptc) by Vercel Labs.

The code isn’t here yet. It moves in soon, with its whole history.

- **Native, no compromise.** Your functions become machine code. An engine only comes along for packages we can’t compile yet, and the build tells you when it does.
- **As fast as C, or it’s a bug.** If the same loop in C runs faster, we read the assembly until we know why.
- **Output you can read.** Every instruction should have a reason to be there. More code is fine when it’s faster. Mystery code isn’t.
- **TypeScript all the way down.** The compiler is TypeScript and compiles itself. Most of the runtime is still C, and it’s moving over. In the end C++ gets the primitives and TypeScript gets everything else.
- **Your types are for the machine too.** They decide layouts, integers and calls. Cast something unknown, and the types you claimed get checked.
- **Node.js is the spec.** A program should mean what it means under Node.js 26. What we can’t do yet should fail at compile time. Some of it still waits until run time, and we keep the list.
- **Threads share memory.** `publish()` a graph of objects once, and every worker reads the same copy.
- **Few guests.** A library may stay until we can do better without it. QuickJS is packing.
- **Day one, year ten.** If we started today, what would we build? Ten years from now, what will we wish we’d changed?
- **No shit.** Be generous with effort. Be stingy with the complexity that outlives it.

Some of this is true today, and the rest is what we work on every day. The interpreter, the type checker and the prover come next.

```ts
// hello.ts
const hour: number = new Date().getHours();
console.log(hour < 18 ? "Good day." : "Good evening.");
```

```sh
even build hello.ts -o hello
./hello
```

## Name

Evensong is the service sung at the end of the day. This one got its name on Christmas Eve. The command is `even`, as in “it can even build itself”.

## License

[Apache-2.0](LICENSE), like scriptc.
