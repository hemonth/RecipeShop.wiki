```Ahead-of-time``` (AOT) compiler can catch template errors early and improve performance by compiling at build time.

* An Angular application consists large number of components and HTML templates. The components and templates must be converted to executable JavaScript by the Angular compiler, before the browser can render the application.

* You can compile the app in the browser, at runtime, as the application loads, using the ```Just-in-time``` (JIT) compiler. This is the ```standard development approach```. It's great but it has shortcomings.

* JIT compilation incurs a runtime performance penalty. Views take longer to render because of the in-browser compilation step. The application is bigger because it includes the Angular compiler and a lot of library code that the application won't actually need. Bigger applications take longer time to transmit and are slower to load.

* Compilation can uncover many component-template binding errors. JIT compilation discovers them at runtime, which is late in the process.

* With ```AOT```, the compiler runs once at build time using one set of libraries; with ```JIT``` it runs every time for every user at runtime using a different set of libraries.

## **Why AOT?**

### Faster rendering

With AOT, the browser downloads a pre-compiled version of the application. The browser loads executable code so it can render the application immediately, without waiting to compile the app first.

### Fewer asynchronous requests

The compiler inlines external HTML templates and CSS style sheets within the application JavaScript, eliminating separate ajax requests for those source files.

### Smaller Angular framework download size

There's no need to download the Angular compiler if the app is already compiled. The compiler is roughly half of Angular itself, so omitting it dramatically reduces the application payload.

### Detect template errors earlier

The AOT compiler detects and reports template binding errors during the build step before users can see them.

### Better security

AOT compiles HTML templates and components into JavaScript files long before they are served to the client. With no templates to read and no risky client-side HTML or JavaScript evaluation, there are fewer opportunities for injection attacks.


```
C:\Users\hemonth.mandava.SSTECH\Desktop\Angular4\RecipeShop>ng build --prod --aot
Hash: a15854b545c31f1ed137
Time: 64178ms
chunk    {0} 0.f67788f63a5561b34636.chunk.js 82.7 kB {2} [rendered]
chunk    {1} polyfills.65802bc55e7d2fd7e89d.bundle.js (polyfills) 160 kB {5} [initial] [rendered]
chunk    {2} main.093fbed3d4919c9eb6f1.bundle.js (main) 183 kB {4} [initial] [rendered]
chunk    {3} styles.176e4d821cc3a21887b2.bundle.css (styles) 122 bytes {5} [initial] [rendered]
chunk    {4} vendor.cc6826422a8d2ecb154a.bundle.js (vendor) 4.72 MB [initial] [rendered]
chunk    {5} inline.20949ce99e8c257aa593.bundle.js (inline) 0 bytes [entry] [rendered]

C:\Users\hemonth.mandava.SSTECH\Desktop\Angular4\RecipeShop>
```