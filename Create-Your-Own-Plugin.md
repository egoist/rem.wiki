It's easy to create a plugin if you know some JavaScript!

A plugin is simply a folder which only contains a single file:

└── index.js

If your folder is named `clone`, when user inputs `clone vuejs/vue` your plugin will be used.

---

To display some results, you're supposed to export a function which take `args` `_` as its arguments:

```js
/**
@param args {Object} - user's input string and parsed by the `minimist` module
@param _ {Object} - some built-in utilities
@return items
*/
module.exports = function (args, _) {
  return [
    {
      title: 'result 1',
      action() {
        _.open('http://a.com')
      }
    },
    {
      title: 'result 2',
      action() {
        _.open('http://b.com')
      }
    }
  ]
}
```

---

Finally, move your folder to `~/.rem/plugins/`.