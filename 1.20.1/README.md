# sculk - Minecraft 1.20.1 portu

Ana proje (`../`) Fabric 1.21.1 icindir ve degismedi. Bu klasor ayni kaynagin 1.20.1 surumudur.

| | |
|---|---|
| Minecraft | 1.20.1 |
| Fabric Loader | 0.15.11 (>=0.14.21) |
| Fabric API | 0.92.2+1.20.1 |
| Yarn | 1.20.1+build.10 |
| Java | 17 (derleme JDK 21 ile de olur, `release 17`) |

## Build

GitHub: Actions -> **Build 1.20.1** -> Run workflow (jar: `sculk-1.20.1` artifact).
Yerel: `cd 1.20.1 && ./gradlew build`

Bu port internetsiz ortamda elle yapildi, derlenmedi. Ilk build'de cikan hatalari "Hata ozeti" adimindan al.

## 1.21.1 -> 1.20.1 degisiklikleri

- `Identifier.of(a, b)` -> `new Identifier(a, b)`
- Tessellator: `begin(mode, fmt)` -> `getBuffer().begin(mode, fmt)`; her `vertex()...color()` sonrasi `.next()`. Gfx ve Render2D uzun omurlu batch'ler icin kendi `BufferBuilder`'ini kullanir (1.20.1'de Tessellator tek paylasimli buffer).
- Tick delta: `getRenderTickCounter().getTickDelta(true)` -> `getTickDelta()`; `HudRenderCallback` lambda'si `(ctx, float)`.
- Screen: `renderBackground(DrawContext)`, `mouseScrolled(x, y, amount)`. ClickGUI blur (`applyBlur`) 1.20.1'de yok, kaldirildi.
- AutoFirework: `FireworksComponent` -> `Fireworks.Flight` NBT.
- Erisim mesafesi: `getEntityInteractionRange` / `getBlockInteractionRange` yok -> `hasExtendedReach()` (3 / 6) ve `getReachDistance()`.
- Skin: `getSkinTextures().texture()` -> `getSkinTexture()`.
- **Mace yok** (1.21 ozelligi): AttackAura mace modu / Auto Mace bu surumde calismaz.
- EntityEsp / Tracers: buffer artik ilk cizimde baslatilir (bos karede acik buffer kalmasin diye).
- Mixin'ler ayni; `compatibilityLevel` JAVA_17.
