# Third-party notices

Pupazzetto is a project by Dr. Fabio Mariani. This attribution does not replace component authorship.

The assembly editor includes adapted code from [SketchForge-3D](https://github.com/Formsmith746/SketchForge-3D) by Formsmith746 and SketchForge contributors, under AGPL-3.0-only. The complete project license remains in [LICENSE](LICENSE). Original source notices remain applicable.

Sculpt integrates and ports sculpting algorithms from [SculptGL](https://github.com/stephomi/sculptgl) by Stéphane Ginier, revision `8e45dafc0f7906e5238dfffc1a2df742bd25f29d`. It is an algorithm integration, not a second unmodified application. [Adaptation details](docs/SCULPTGL_BRUSH_PROVENANCE.md). The complete upstream MIT notice follows, unchanged:

```text
MIT License

Copyright (c) 2019 Stéphane GINIER

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

Other bundled dependencies retain their distributed licenses and notices, including Three (MIT), three-mesh-bvh (MIT) and Manifold (Apache-2.0). Their package names and vendor APIs are unchanged.

The interface uses [Lucide](https://lucide.dev/) icons (ISC). Stylized modular character geometry comes from Blender Studio Human Base Meshes v1.4.1, with Paul Kotelevets credited in the source metadata (CC0). See [character provenance](apps/web/public/assets/pupazzetto/modular-kit.CC0.txt) for the source archive, selected collections and conversion details.

The CAD workers load [occt-wasm 3.6.1](https://github.com/andymai/occt-wasm/tree/v3.6.1). Its build tooling and wrapper are MIT or Apache-2.0. Its WebAssembly includes Open CASCADE Technology from [the pinned OCCT submodule](https://github.com/andymai/OCCT/tree/6e1fe656bf028bf0004482c389661587b269fc65), whose license and exception accompany that source. The development release provides both source archives in `source/vendor/`.

The Sculpt recovery worker includes CGAL, Boost headers and the Emscripten runtime. See the [native recovery notices](native/sculpt-recovery/THIRD_PARTY_NOTICES.txt), [native component licenses](native/sculpt-recovery/licenses), and the corresponding-source link in the published editor's Settings.

## Lucide icon license

ISC License

Copyright (c) for portions of Lucide are held by Cole Bemis 2013-2022 as part of Feather (MIT). All other copyright (c) for Lucide are held by Lucide Contributors 2022.

Permission to use, copy, modify, and/or distribute this software for any
purpose with or without fee is hereby granted, provided that the above
copyright notice and this permission notice appear in all copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF
OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.
