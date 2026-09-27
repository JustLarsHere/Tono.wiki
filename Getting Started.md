To make a plugin for Tono simply start off by creating a new project folder in your preferred IDE (or repo if you want automatic updates) with the following file:

`meta.json`
```js
{
  "name": "Radio Plugin", // display name
  "id": "com.name.author", // unique id
  "description": "A music provider for radios around the world!",
  "repo": "", // leave empty if you aren't using a repository
  "version": "2.0.0", // the plugin version
  "language": "rust/js"// you must choose one
}
```

It is important to decide now whether you wish to make your plugin in Rust or JS.

Since Tono is made with Tauri, plugins made in Rust are executed in the backend, and has a lot of technical audio capabilities.
On the other hand plugins made in JS run on the frontend in a local webserver, meaning it does NOT have any access to os-level libs. 

Performance wise, Rust does not necessarily have an edge over JS in audio, the difference being negligible.

Due to the contexts in which they run JS is generally regarded as the safer option, although what you choose is more about personal preference. If you have not coded a lot before, JS is recommended.

[[JS Documentation|JavaScript]] - [[Rust Documentation|Rust]]

> [!NOTE]
> Since the plugin api for Rust and JS is handled by two different developers the available APIs don't necessarily overlap exactly.
>
> While we constantly try to bridge the gap, please always refer to the correct documentation before asking us to match one languages feature to the other.