# Webassembly

In this project we use the WebAssemby which is a new type of code that can be run in modern web browsers- it is a low level language with a compact binary format that runs with near-native performance and provides languages such as Rust  with a compilation target so that they can run on the web. It is also designed to run alongside JavaScript, allowing both to work together.

# Create Rust library for Wasm
## To add Wasm to the React app, you need to follow these steps.

    * Create Rust library with cargo.
    * Implement a Rust function that you want to call from JavaScript.
    * Wrap the function with wasm-bindgen to export it as Wasm.
    * Build as Wasm library with wasm-pack.
    * Call the Wasm function from the React app.

## Create Rust library with cargo.
Create Rust library with cargo.
$ cargo new wasm-lib --lib
     Created library `wasm-lib` package

## Implement a Rust function that you want to call from JavaScript.

See https://github.com/mahmoudKALLEL2/refresh-device/blob/main/src/lib.rs

You can run an unittest like this. In this time, the function is built as native environment not Wasm.
$ cargo test

## Wrap the function with wasm-bindgen to export it as Wasm.
[wasm-bindgen](https://rustwasm.github.io/wasm-bindgen/introduction.html) is Rust library that facilitate high-level interactions between Wasm and JavaScript. For example, you can call Rust(Wasm) from JavaScript, and vice versa.

To add wasm-bindgen dependency, you need to add it to Cargo.toml.

See https://github.com/mahmoudKALLEL2/refresh-device/blob/main/Cargo.toml

Then, Let's wrap the function with wasm-bindgen. Notice that only public function can be exported.

`+use wasm_bindgen::prelude::*;`

`+#[wasm_bindgen]`


See https://github.com/mahmoudKALLEL2/refresh-device/blob/main/src/lib.rs

## Build as Wasm library with wasm-pack

By using wasm-bindgen, you can build Rust as Wasm. However, To load and run Wasm from JavaScript, You need some JavaScript boilerplate codes (like WebAssembly.instantiate).

To do that, you can use [wasm-pack](https://github.com/rustwasm/wasm-pack)!

At first, you need to install it.
`$ cd ..`
`$ cargo install wasm-pack`
`$ wasm-pack --version`
`wasm-pack 0.10.2`

Then, let's add npm script to call it by npm run build:wasm.

`  "scripts": {`
    `"start": "react-scripts start",`
    `"build": "react-scripts build",`
`+    "build:wasm": "cd wasm-lib && wasm-pack build --target web --out-dir pkg",`
    `"test": "react-scripts test",`
    `"eject": "react-scripts eject"`
  `},`

Finally, you can build Rust as Wasm and generate some boilerplate codes.
`wasm-pack build --target web`

You noticed package.json file was generated.

 tree pkg/
pkg/
├── package.json
├── README.md
├── refresh_device_bg.wasm
├── refresh_device_bg.wasm.d.ts
├── refresh_device.d.ts
└── refresh_device.js

0 directories, 6 files

That's all what we need from our Rust Project, right now we need to make the required changes in our react project to call Rust APIs.

# Call the Wasm function from the React app.

See https://github.com/mahmoudKALLEL2/my-react-app-refresh/blob/main/src/App.js

Finaly, you can launch from your browser `http://localhost:3000/` 
