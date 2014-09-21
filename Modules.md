The module is the independent build unit.

The module represents some functional that can be accessed using module's namespace.

```javascript
var some = B.Module.createSome();
```

If you want to declare a new module, add description to the `build`\\`modules.json`.

```javascript
{
    'module-name': {
        src: ['file-a.js', 'file-b.js', 'file-c.js'],
        test: ['file-a.js', 'file-b.js', 'file-c.js']
    },
    ...
};
```

If your module requires another modules, add declaration to the `build`\\`deps.json`.

```javascript
{
    'module-name': {
        deps: ['some-module', 'another-module']
    },
    ...
};
```
