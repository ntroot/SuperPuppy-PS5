# Üçüncü taraf bileşenler

| Bileşen | Nerede | Kaynak | Lisans |
|---|---|---|---|
| Andika (yazı tipi) | `Assets/SuperPuppy/Resources/fonts/Andika-*.ttf` | SIL International | SIL OFL 1.1, metni: `Licenses/Andika-OFL.txt` |
| Material Icons (simge yazı tipi) | `Assets/SuperPuppy/Resources/fonts/MaterialIcons-Regular.otf` | Google, Flutter SDK ile gelen sürüm | Apache 2.0 |
| TextMesh Pro Essential Resources | `Assets/TextMesh Pro/` | Unity | Unity Companion License; içindeki Liberation Sans SIL OFL 1.1 |
| Unity paketleri (URP, Input System, TextMeshPro, Newtonsoft JSON, Test Framework) | `Packages/manifest.json` | Unity | Unity Companion License; Newtonsoft.Json MIT |

## Kendi üretimimiz
- 3D modeller: `Art/blender/*.py` betiklerinden üretilir. Hazır model paketi kullanılmadı.
- Oyun sesleri: `Art/audio/gen.py` ile üretilir. Müzikler telefon projesindeki `Tools/make_music.py` ile üretilir.
- Soru içeriği, resimler ve ortak ses efektleri: PupilStation (`parlak_adimlar`) projesinden alınır.
