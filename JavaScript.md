## Making plugins in JS
Here you will find out the basic structure to develop a plugins in JS:

`main.js`
```js
export default {
  search: async (query, bapi) => {},

  getStream: async (track, bapi) => {}
};
```


### Bridging the gap with `bapi`
Rust has a much more powerful api out of the box, both in audio and OS level access. Since I maintain the JS Plugin system, I have inserted `bapi`; It's an api that aims to bridge some functionalities available in Rust (access to filesystem, buffers,..) in a safe manner.