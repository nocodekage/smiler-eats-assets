# three.js 0.160.0 (our own copy)

These are the only three.js files the site uses. They are kept here, and published in the public assets repository, so
the live site doesn't depend on a package CDN serving the right code.

- Source: the official npm package `three@0.160.0`, https://registry.npmjs.org/three/-/three-0.160.0.tgz
- That download matched the registry's published hash:
  `sha512-DLU8lc0zNIPkM7rH5/e1Ks1Z8tWCGRq6g8mPowdDJpw1CFBJMU7UoJjC6PefXW7z//SSl0b2+GCw14LB+uDhng==`
- Licence: MIT, see `LICENSE` (copyright the three.js authors).

Files, at the same paths as in the package:

- `build/three.module.js`: unchanged.
- `examples/jsm/loaders/GLTFLoader.js`: one line changed. It imported from `'three'`, which only works with an import map,
  and the Hub page can't have one. It now imports `'../../../build/three.module.js'`, the same file by its path.
- `examples/jsm/utils/BufferGeometryUtils.js` (needed by GLTFLoader): the same one-line change.

To move to another three.js version, repeat this for the new version in a new folder, update `THREE_DIR` in
`tools/build_hub.py` and the import map in `index.html`, and test everything again.
