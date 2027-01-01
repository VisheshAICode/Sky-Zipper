# Sky Zipper

**The sky has a zipper. So I opened it.**

It rains. A long brass zip hangs in the middle of the clouds, and a red cord hangs down from it. Somebody in a yellow raincoat takes the cord and pulls. It is stuck. One more pull, and the grey sky opens like a jacket: behind it is a warm morning with a sea of clouds, and hot-air balloons come out. The whole old sky slides away like a curtain. Then a second, smaller zip in the new sky begins to move by itself.

By **Vishesh AI & Code** (Vishesh_Ai_Code) · BUILD BEYOND LIMITS.

## Features

- The sky is one piece of cloth. When the zip opens, the cloth has to go somewhere, so it makes folds
- Brass teeth that follow the edge of the cloth, a slider with ring and tab
- Real volume clouds behind it, with light and shadow from the sun
- Flowers open exactly where the new light falls on the grass
- 170,000 blades of grass, 13 balloons, rain that becomes golden in the light
- Hold the zip yourself: press `M` and move the mouse
- No image files, no 3D model files, no video footage

## Technologies

Python, NumPy, ModernGL (OpenGL, GLSL), Pillow and pygame-ce.

## Dependencies

Python 3.10 or newer, a graphics driver with OpenGL 3.3, and the packages in `requirements.txt`. A computer with a graphics card runs it smoothly.

## Installation

Unzip `Sky_Zipper.zip`, open a terminal in the folder `Sky_Zipper` and run:

```bash
pip install -r requirements.txt
```

## Run it

```bash
python main.py
```

Bigger window: `python main.py --size 1200 1235`

Save every frame of the film as a picture: `python main.py --frames out`

## Controls

| Control | What it does |
|---|---|
| `M` | Hold the zip yourself: move the mouse up and down. Press `M` again to go back to the film |
| Drag | Turn the camera |
| Mouse wheel | Zoom |
| `1` to `4` | Jump to Sky, Pull, Open or Beyond |
| `Space` | Pause |
| `R` | Start again |
| `Esc` | Close |

The program has no sound: the music in the reel was made separately.

## Project structure

```
Sky_Zipper/
├── main.py            window, controls, saving frames
├── story.py           the timing, the hands, the camera
├── cloth.py           the sky as cloth, the teeth, the metal
├── beyond.py          clouds, hill, flowers, rain, last colours
├── painter.py         draws everything in the right order
├── shapes.py          small 3D shapes made from numbers
├── requirements.txt
└── README.md
```

## Make it yours

- **What is behind the sky?** Change `DREAM` in `beyond.py`: the function `sky` has the colours
- Another coat: `coat` in `hero` in `painter.py`
- More balloons: the list `balloons` in `painter.py`
- Wider opening: the function `opening` in `story.py`
