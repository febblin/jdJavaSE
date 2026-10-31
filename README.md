# jdJavaSE — Java Runtime для Sony PlayStation Portable

**Запускайте стандартные Java-игры на PSP. Без пересборки. Без изучения PSPSDK.**

[![Version](https://img.shields.io/badge/version-8.1-blue)]()
[![Platform](https://img.shields.io/badge/platform-PSP%20%7C%20PPSSPP%20%7C%20PC-lightgrey)]()
[![Java](https://img.shields.io/badge/java-7-orange)]()
[![LWJGL](https://img.shields.io/badge/LWJGL-2.9.x-red)]()

---

## Что это

**jdJavaSE** — виртуальная машина Java для Sony PlayStation Portable. Берёт стандартный `.jar` файл, скомпилированный под Java 7 с LWJGL 2, и запускает его на PSP.

Java-программист пишет обычный код — `Frame`, `Graphics`, `GL11`, `ArrayList`, `Vector3`. Ему не нужно знать про `sceGu`, VFPU или PSPSDK. jdJavaSE транслирует всё в железо PSP.

> Разработка на PSP перестаёт быть разработкой на PSP.  
> Она становится разработкой на Java с PSP-таргетом.

---

## Что нового в 8.1

### 🎮 Пакет `jdjava.physics` полностью нативен

- **5 классов:** `Heightmap`, `TriGrid`, `PhysicsWorld`, `PlayerController`, `PhysicsDebugRenderer`
- Полностью C-реализация: spatial hash треугольников, capsule collision, raycast, гравитация, FPS-контроллер
- Данные вне GC-heap через `memalign(16)` — не съедают 8 MB Java-heap

### 🏝 IslandWalker — референсный проект

3D FPS-игра с полноценной физикой и коллайдерами. **9737 треугольников, 30 FPS, 50% CPU на реальной PSP.**

### 📏 Правило двух пулов

Java-heap (8 MB BSS) и libc-heap (`memalign`) — независимы. BSS съедает RAM PSP, поэтому физика, текстуры и JDMD конкурируют за остаток. Решение: **HEAP_SIZE = 8 MB, не больше.**

### 📖 Консолидированная документация

Все правила разработки (native bridge, GE, память, Java API) собраны в едином техдоке версии 8.1.

---

## Возможности

### Java RTL (Java 7)

| Пакет | Покрытие |
|---|---|
| `java.lang` | Object, String, StringBuilder, Integer, Long, Float, Double, Character, Math, System, Thread.sleep, Enum, Throwable |
| `java.util` | ArrayList, HashMap, LinkedHashMap, LinkedHashSet, Collections, Objects, Arrays, StringTokenizer, Scanner, Random |
| `java.io` | File, FileInputStream, InputStream, InputStreamReader, BufferedReader, StringReader, PrintStream, Console |
| `java.nio` | Buffer, ByteOrder, ByteBuffer, FloatBuffer, ShortBuffer, IntBuffer, Charset |
| `java.awt` | Frame, Panel, Component, Graphics, Graphics2D, Color, Image, BufferedImage, ImageIO, TexturePaint, BufferStrategy, Rectangle, Point, Dimension |
| `javax.sound.sampled` | AudioSystem, AudioFormat, AudioInputStream, Clip, FloatControl |

### LWJGL 2

| Класс | Покрытие |
|---|---|
| `Display` | create, update, isCloseRequested, destroy, setDisplayMode, sync |
| `GL11` | Clear, Viewport, Matrix stack, Vertex arrays, Textures, DrawArrays, DrawElements, BlendFunc, DepthMask |
| `GL15` | glGenBuffers, glBindBuffer, glBufferData (ByteBuffer + FloatBuffer) |
| `GLU` | gluLookAt |
| `BufferUtils` | getBufferAddress, zeroBuffer0 |
| `Keyboard` / `Mouse` | isKeyDown, isButtonDown, getX/Y/DX/DY, poll |

### Расширения jdJava

| Пакет | Классы |
|---|---|
| `jdjava.math` | Vector2, Vector3, Vector4, MathUtils (VFPU-ускорение) |
| `jdjava.assets` | AssetsManager (формат JDMD — бинарные 3D-модели) |
| `jdjava.physics` | Heightmap, TriGrid, PhysicsWorld, PlayerController (новое в 8.1) |

---

## Производительность (реальная PSP)

| Тест | FPS | CPU | Описание |
|---|---|---|---|
| **IslandWalker** | **30** | **~50%** | 3D FPS + физика + текстура + звук |
| Camera3DTest | 60 | ~4% | Летающая камера |
| Utah Teapot | 60 | ~15% | 3D модель |
| Wolf3D | 20-25 | ~80% | Raycasting |
| Launcher | 60 | — | 2D AWT |

---

## Быстрый старт

### Требования

- PSP Fat/Slim/3000 с кастомной прошивкой (6.60/6.61 LME или PRO)
- Java 7 (для компиляции игр) + LWJGL 2.9.x
- PPSSPP (для тестирования) — опционально

### Установка

1. Скачай последний релиз
2. Распакуй в `ms0:/PSP/GAME/jdJavaSE/`
3. Положи свой `.jar` в `ms0:/PSP/GAME/jdJavaSE/games/<Имя>/`
4. Запусти `EBOOT.PBP` через XMB
5. Выбери игру из Launcher

### Ограничения

- **Heap: 8 MB.** Большие проекты не влезут.
- **Нет рефлексии, Swing, Regex, `String.split`.**
- **No `athrow`.** Исключения завершают игру.
- **Java 7 API.** Не Java 21.

---

## Правила разработки (краткая версия)

- **HEAP_SIZE = 8 MB** (не 16, не 4). Проверено на Fat PSP.
- **Крупные данные (>64 KB) — вне GC-heap** через `memalign`.
- **Native bridge:** `value_t = int32`, long/double — 2 слота (`args[0]=high`, `args[1]=low`).
- **Не создавать Java-объекты в native hot path.**
- **Никаких `athrow` из native.** Молча дефолт.
- **`add_display_line` может ломать GE state.** Использовать `add_log_line`.
- **Не парсить текстовые форматы на PSP.** OBJ → JDMD на ПК.
- **`FloatBuffer` для VBO,** не `ByteBuffer.asFloatBuffer().put()` (segfault на PC).

Полная версия — в технической документации (v8.1).

---


---

## Связанные проекты

- **[IslandWalker](https://github.com/febblin/IslandWalker)** — референсная 3D-игра на jdJavaSE
- **Castle** — тестовая сцена JDMD
- **Wolf3D** — порт raycasting-шутера

---

## Roadmap

- [ ] Индексация `glDrawElements` (10k+ треугольников без heap)
- [ ] `glTexSubImage2D`, `glLineWidth`, `glPolygonMode`
- [ ] Освещение в реальном времени (`sceGuLight`)
- [ ] `ByteArrayInputStream` / `BufferedInputStream` (обход AudioSystem на Java 21)
- [ ] Реальная реализация `PhysicsDebugRenderer`
- [ ] SourceDataLine, LineListener, PAN

---

## Лицензия

Смотри `LICENSE` в репозитории.

---

**jdJavaSE** — мост между двумя мирами, которые никогда не встречались.  
Java-программист не должен переучиваться, чтобы запустить свою игру на PSP.  
Он должен просто положить свой `.jar` рядом с `EBOOT.PBP` — и всё заработает.
