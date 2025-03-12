## Runtime

* https://doc.rust-lang.org/reference/runtime.html
* https://www.osohq.com/post/rust-reflection-pt-1

## Compiletime

* https://www.shuttle.rs/blog/2022/12/23/procedural-macros

## Assertion

Rust assertions can be disabled by the `debug_assert!` macro.

## Rust for Basic Devs
| Regex                             | Rust Code                          | QBasic Code                |
|-----------------------------------|------------------------------------|----------------------------|
| `let (\w+) = (.+);`               | `let x = 42;`                      | `x = 42`                   |
| `println!\("(.*)"\);`             | `println!("Hello, world!");`        | `PRINT "Hello, world!"`    |
| `fn (\w+)\(.*\) {`                | `fn add(a: i32, b: i32) {`           | `FUNCTION add(a, b)`        |
