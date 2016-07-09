It's easy to create a plugin if you know some JavaScript!

A plugin is simply a folder which only contains a single file:

└── index.js

You're supposed to export a function which take `args` `_` as its arguments:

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
