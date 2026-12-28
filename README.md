# Scene Graph: a home robot that finds the object you describe

[![English](https://img.shields.io/badge/lang-English-blue)](README.md) [![繁體中文](https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-lightgrey)](README.zh-TW.md)

Part 2 of the project *"Take Me to the chair nearest to the table: Scene Graph Item Search and PPO Navigation in a Digital Twin"*.
Part 1 (PPO navigation benchmark): [rl_navigation_benchmark](https://github.com/cheehan2388/rl_navigation_benchmark).

A robot drives around a simulated home (ROS 2 Jazzy + Gazebo Harmonic). It finds the furniture with our own YOLO
segmentation model and an RGB-D camera, and stores what each object is and where it is on the SLAM map: the scene graph.
Then you type a sentence, for example 「去電視右邊的花瓶」 (go to the vase to the right of the TV), and it drives there.
Plain sentences are handled by a keyword table. Claude is asked only when the table is not sure, it may only pick an
object that is already in the scene graph, and every answer is checked again with the map coordinates before the robot
moves. When several objects fit, the robot asks which one.

Commands are typed in Chinese. The keyword table knows Traditional and Simplified Chinese words only; any other wording goes to Claude.

## Demo 1: seven commands, each to one particular vase

![Seven commands: map with the scene graph, robot camera and YOLO output](docs/media/relation_test.gif)

The home has four identical vases, so they can only be told apart by what they are next to, on, left of or right of.
Left: the map and the scene graph (red = target, blue = planned path, green = the path the robot drove).
Top right: the robot's camera. Bottom right: the YOLO output.
4x speed. The commands were given in Chinese; the text on screen is a translation.

**Result: all 7 correct.** In 5 the robot arrived and stopped 0.87–0.98 m from the target. The other 2 are there to test
refusing: there is no vase on the bed, and the dining table is visible from all sides, so it has no fixed front and
left/right cannot be decided.
[Full video](docs/media/relation_test.mp4) · To run it yourself, see "Send the robot to an object" below.

Limits: all tests are in the same simulated home, and every target is a vase.

## Demo 2: when it is not clear, the robot asks

![Chat window: the robot asks which vase is meant](docs/media/ask_back_chat.gif)

A recording of the chat window, 3x speed. What is said:

| | Chinese | Meaning |
|---|---|---|
| user | 去花瓶前面 | go to the front of the vase |
| robot | 有 4 個花瓶，要哪一個？ | there are 4 vases, which one? (lists them: left of the bed, left of the TV, right of the TV, on the table) |
| user | 去找電視機旁邊的 | the one next to the TV |
| robot | 電視左邊還是右邊的花瓶？ | the vase left or right of the TV? |
| user | 電視機右邊的花瓶 | the vase to the right of the TV |
| robot | 好，去電視右邊的花瓶 | OK, going to the vase to the right of the TV |

A sentence goes to the keyword table first (`query.py`). Claude is asked only when the table does not understand it
(`ask_claude.py`). Whoever gave the answer, it is computed again from the scene-graph coordinates before the robot drives
(`check.py`): a wrong answer is sent back, and when several objects fit, the user is asked (`harness.py`).

Offline test with 57 sentences (`./tools/mapping.sh ask`, model claude-sonnet-4-6, one run): 56 picked the right object;
of the 15 where it should ask back, it asked in 14; of the 38 clear sentences, it asked once more than needed in 3.
We wrote the sentences and the expected answers ourselves during development; they are not from outside testers.

## Demo 3: our own YOLO model and the scene graph it produced

| YOLO (`models/home_seg.pt`, 7 classes) | Scene graph (stars = true furniture positions) |
|---|---|
| ![YOLO masks while the robot turns in the living room](docs/media/yolo_home_seg.gif) | <img src="docs/scene_graph_latest_map.png" width="460" alt="Scene graph on the floor plan: confirmed objects with the number of views and hits"> |

- YOLO: on 240 photos that were not used for training, it finds 94% of the objects and 98% of its boxes are right
  (the stock yolo11s-seg: 39% / 83%).
- Scene graph: an object counts only after it has been seen from 3 different directions and at least 30 times.
  All 11 pieces of furniture were found, with no extra objects; mean position error 0.15 m (`./tools/mapping.sh eval`).
  `5v/454h` next to an object means "seen from 5 directions, 454 times in total".

---

## Mapping and building the scene graph (Gazebo home)

One drive around the home produces two things:

1. **SLAM map**: `maps/home_map.yaml` / `.pgm` (occupancy grid of the walls and furniture legs)
2. **Scene graph**: `data/scene_graph.json` (what each piece of furniture is, where it is on the map, and how the objects relate in space)

Later, a command such as 「去電視右邊的花瓶」 looks up the position in the scene graph and hands it to the navigation layer.

> **Interactive lessons (open in a browser, in Chinese): `docs/tf_lesson.html` (where the robot is) → `docs/scene_graph_lesson.html` (how objects are remembered and the vase is found)**

> **How the scene graph is built, what each parameter does and how to tune it (in Chinese) → [docs/SCENE_GRAPH_PIPELINE.md](docs/SCENE_GRAPH_PIPELINE.md)**

---

## Install (first time)

You need ROS 2 Jazzy, Gazebo Harmonic, slam_toolbox and nav2 (map_server, amcl). The Python environment for YOLO and Claude goes **next to** the project folder:

```bash
python3 -m venv --system-site-packages ../scene_graph_env
../scene_graph_env/bin/pip install ultralytics anthropic brotli
colcon build --symlink-install --packages-select scene_graph_pkg
```

---

## Send the robot to an object (map and scene graph already made)

```bash
./tools/mapping.sh stop      # first stop anything left over from the last run
./tools/mapping.sh demo      # starts everything: Gazebo + RViz + localization + scene graph + navigation + chat window
```

`demo` runs `ros2 launch scene_graph_pkg demo.launch.py`. Type in the chat window, for example 「去花瓶」 (go to the vase); 「停下來」 (stop) stops the robot at once.
The chat window opens in Windows Terminal. If you do not have it, open another terminal:

```bash
./tools/mapping.sh chat                          # keep talking; add -v to see how it decides
./tools/mapping.sh find 帮我找到床旁边的花瓶      # one command ("find the vase next to the bed"), ends on arrival
```

How a sentence is split into "reference object + relation + target" is in `query.py` (a keyword table, not a language model).
Claude is asked only when the rules find no object or the sentence has a word they do not know
(「靠近」 "close to", 「臥室」 "bedroom", 「我想睡覺」 "I want to sleep"); see `ask_claude.py`, with its instructions in `robot_rules.md`.
Whoever gave the answer, it must pass `check.py` before the robot drives: the answer is computed again from the scene-graph coordinates.
A wrong answer is sent back to Claude. When several objects fit (the home has 4 vases), the user is asked.
What cannot be computed (「比較高的」 "the taller one") is confirmed with the user first.
The loop is in `harness.py`: at most 3 send-backs and 2 questions, and with no reply for 30 seconds the robot does not go.
Claude can only choose the id of one object in the scene graph, and the position always comes from the scene graph;
if nothing fits, it answers that there is none and the robot stays where it is.
Path planning and where to stop are in `navigator.py`. Supported relations:
"next to / near", "on" (the vase on the table), "left / right / front / behind" (the vase to the right of the TV).
Left and right are those of **a person standing in front of the object and looking at it**. An object in the middle of a room
that is visible from all sides (for example the dining table) has no front, and the robot says it cannot tell left from right.

```bash
./tools/mapping.sh ask                    # ask 57 sentences and mark the answers (no simulator needed, about 0.7 USD)
./tools/mapping.sh ask 我想睡覺 去桌子      # try your own sentences ("I want to sleep", "go to the table")
```

### Claude setup

```bash
../scene_graph_env/bin/pip install -U anthropic brotli
echo 'ANTHROPIC_API_KEY=your-key' > .env && chmod 600 .env    # .env is in .gitignore, do not commit it
```

`mapping.sh demo` and `graph` read `.env`. Without a key or without network, only the rules are used; when the rules are not sure, the robot asks the user and does not guess.
If you do not want Claude, leave `.env` out (or add `-p llm_model:="''"` when you start `scene_graph_node` yourself).
When Claude is asked, the sentence and the scene graph (object names, positions, distances) are sent to Anthropic.

## Mapping again

One terminal per command (all in the project folder):

```bash
./tools/mapping.sh sim          # 1. Gazebo home + bridge + SLAM (add false = headless)
./tools/mapping.sh graph        # 2. YOLO object positions + scene graph
./tools/mapping.sh rviz         # 3. (optional) map, lidar, scene graph, YOLO image
./tools/mapping.sh teleop       # 4. drive with the keyboard: i forward , back j/l turn k stop
#    or drive the tour:  python3 tools/home_tour.py        (one lap)
#    or keep driving:    ./tools/patrol.sh 4                (4 laps, save + evaluate after each)
./tools/mapping.sh save         # 5. save the map + scene graph
./tools/mapping.sh eval         # 6. scene graph vs the true furniture positions
./tools/mapping.sh stop         #    stop everything
```

Driving tips: go slowly, turn once on the spot in every room, and pass the furniture from **different directions**.
An object enters the scene graph only after it was seen from **≥3 different directions (≥30° apart)** and **≥30 times**.

> Before mapping again, move the old `data/detections.jsonl` away, or the new records are appended to the old ones.

Parameters can be tuned without driving again: every detection is logged in `data/detections.jsonl` and can be replayed offline:

```bash
python3 tools/replay_detections.py --min-views 4 --min-view-angle 40 --plot /tmp/plot.png
python3 tools/replay_detections.py --sweep
```

Query the scene graph:

```bash
ros2 topic echo /scene_graph/json --once                    # the whole scene graph
ros2 topic pub --once /scene_graph/query std_msgs/msg/String "data: '床旁邊的花瓶'"
ros2 topic echo /scene_graph/query_result                   # the answer (also publishes /goal_pose)
```

---

## Our own YOLO: `models/home_seg.pt`

Classes: bed, couch, dining table (also the coffee table), refrigerator, toilet, tv, vase. **No chairs** (chairs are in the photos but are not labelled).

```bash
source tools/ds_env.sh
./tools/make_dataset.sh                          # photos + automatic labels (80 + 12 random rooms + the real home)
python tools/show_labels.py datasets/home_seg train out.jpg --cls vase     # check the labels by eye
python tools/train_yolo.py train --epochs 30     # about 1 h 50 min on CPU
cp runs/home_seg/weights/best.pt models/home_seg.pt   # this copy is the one the robot (object_mapper) uses
python tools/train_yolo.py test --coco           # test in the real home, compared with yolo11s-seg
```

On 240 photos taken in the real home (not used for training):

| | found (recall) | boxes that are right (precision) |
|---|---|---|
| home_seg (conf 0.5) | 94% | 98% |
| stock yolo11s-seg (conf 0.4) | 39% | 83% |

"The real home" here is the Gazebo home the robot drives in. The furniture models are the same ones as in training;
only the rooms, the placement and the lighting differ. Other furniture or a real camera needs more data and retraining.
New furniture: `KIT` in `sim/dataset_scenes.py`. New classes: `CLASSES` in `make_home_world.py`.

---

## Architecture

```
┌──────────────────────────────── Gazebo Harmonic (gz sim) ─────────────────────────────────┐
│  sim/worlds/home.sdf   12 m x 9 m home: living room, dining room, bedroom with study,     │
│                        bathroom; furniture from Gazebo Fuel (couch, bed, TV, toilet ...)  │
│  sim/models/sg_robot   differential-drive robot, the size of a TurtleBot3 Burger          │
│     ├─ 2D lidar (z 0.11 m, 360°, 8 m)            → gz: /scan                              │
│     ├─ RGB-D camera (z 0.55 m, tilted down       → gz: /camera/image                      │
│     │   0.15 rad, 68.8° horizontal view,               /camera/depth_image                │
│     │   640x480, 10 Hz)                                /camera/camera_info                │
│     └─ DiffDrive plugin                          ← gz: /cmd_vel  → /odom, /tf             │
└───────────────────────────────┬───────────────────────────────────────────────────────────┘
                                │ ros_gz_bridge (parameter_bridge)
                                ▼
┌─────────────────────────────────────── ROS 2 Jazzy ───────────────────────────────────────┐
│                                                                                           │
│  static_transform_publisher   base_link → lidar_link, camera_link                         │
│                                                                                           │
│  ┌─────────────────┐ /scan, /tf(odom→base_link)                                           │
│  │  slam_toolbox   │──────────────► /map  +  TF map → odom                                │
│  └─────────────────┘                    │                                                 │
│                                         │ TF: map→odom→base_link→camera                   │
│  /camera/image ──────┐                  ▼                                                 │
│  /camera/depth_image ┼──►┌──────────────────────────────┐                                 │
│  /camera/camera_info ┘   │  object_mapper               │                                 │
│                          │  1. home_seg (YOLO11n-seg)   │                                 │
│                          │  2. mask depth → 3D point    │                                 │
│                          │  3. TF → map position (x, y) │                                 │
│                          └──────────────┬───────────────┘                                 │
│                                         │ /scene_graph/detections (JSON)                  │
│                                         ▼                                                 │
│                          ┌──────────────────────────────┐                                 │
│                          │  scene_graph_node            │──► /scene_graph/json            │
│                          │  • same class + close: merge │──► /scene_graph/markers (RViz)  │
│                          │  • confirmed after ≥3 views  │──► data/scene_graph.json        │
│                          │  • near / closest_to         │                                 │
│  /scene_graph/query ───► │  • sentence queries          │──► /scene_graph/query_result    │
│                          └──────────────────────────────┘──► /goal_pose                   │
│                                                                                           │
│  teleop_twist_keyboard / tools/home_tour.py ──► /cmd_vel                                  │
│  map_saver_cli (mapping.sh save) ◄── /map  ──► maps/home_map.yaml/.pgm                    │
└───────────────────────────────────────────────────────────────────────────────────────────┘
```

### How an object goes from "the image" to "a point on the map"

Steps, math and design reasons are in [docs/SCENE_GRAPH_PIPELINE.md](docs/SCENE_GRAPH_PIPELINE.md) (in Chinese). In short:

1. **Detect**: home_seg (YOLO11n-seg) finds the object and its mask.
2. **3D**: every pixel in the mask is back-projected with its depth and the camera intrinsics to a 3D point; the median is taken.
3. **Map position**: `map→odom` (latest) × `odom→camera_link` (at the time of the image).
4. **Merge**: detections of the same class within a radius are the same object (`core.py`).
5. **Confirm**: it counts only after it was seen from ≥3 different directions.

### Coordinate frames

The robot starts at the world origin (0, 0) facing +x. The origin of the SLAM `map` frame is that start point, so **map coordinates = Gazebo world coordinates**
and can be compared directly with `sim/worlds/home_objects.json` (the true furniture positions). That is what `mapping.sh eval` does.

---

## Files

| Path | What it is |
|---|---|
| `tools/mapping.sh` | One script for everything (demo / chat / find / ask / sim / graph / nav / teleop / rviz / save / eval / stop) |
| `tools/home_tour.py` | Drives the tour: follows waypoints and turns once on the spot in every room |
| `tools/patrol.sh` | Keeps driving: N laps, save + evaluate after each |
| `tools/replay_detections.py` | Rebuilds the scene graph offline from the logged detections (tuning, sweep, plots) |
| `tools/record_camera.py` | Records a video: camera image and YOLO image side by side |
| `src/scene_graph_pkg/scene_graph_pkg/core.py` | Merging / viewpoints / confirmation / relations (plain Python, no ROS) |
| `docs/SCENE_GRAPH_PIPELINE.md` | How it is built, step by step (in Chinese) |
| `tools/record_demo.py` | Runs the 7-command test on a running demo and records it (English captions) |
| `tools/find.py` | Chat window (`mapping.sh chat`) and single command (`mapping.sh find`) |
| `tools/test_queries.py` | The 57-sentence test (`mapping.sh ask`) |
| `src/scene_graph_pkg/launch/demo.launch.py` | Starts the whole demo |
| `tools/make_dataset.sh`, `capture_dataset.py`, `show_labels.py`, `train_yolo.py` | YOLO dataset, label check, training, test |
| `src/scene_graph_pkg/scene_graph_pkg/query.py` | Chinese sentence → target object (rules) |
| `src/scene_graph_pkg/scene_graph_pkg/ask_claude.py` | When the rules do not understand, asks Claude to pick an object from the scene graph |
| `src/scene_graph_pkg/scene_graph_pkg/robot_rules.md` | Instructions for Claude: when to go, when to ask. A change takes effect with the next sentence |
| `src/scene_graph_pkg/scene_graph_pkg/check.py` | Checks an answer: the object exists, the user mentioned it, the meaning matches, the position is right, only one fits |
| `src/scene_graph_pkg/scene_graph_pkg/harness.py` | The think → check → ask the user loop (no ROS; tested by `test/test_harness.py`) |
| `src/scene_graph_pkg/scene_graph_pkg/navigator.py` | `/goal_pose` (the object's position) → plan a path, drive there, face the object |
| `src/scene_graph_pkg/config/localize_home.yaml` | Localization (AMCL) parameters for demo mode |
| `tools/eval_scene_graph.py` | Scene graph vs true furniture positions (how many found, how large the error, how many extra) |
| `src/scene_graph_pkg/launch/sim_home.launch.py` | Gazebo + bridge + static TF + slam_toolbox (+ RViz) |
| `src/scene_graph_pkg/scene_graph_pkg/object_mapper.py` | home_seg (YOLO11n-seg) + mask depth → map position |
| `src/scene_graph_pkg/scene_graph_pkg/scene_graph_node.py` | Merging, spatial relations, queries, saving |
| `src/scene_graph_pkg/sim/make_home_world.py` | **Generates** `home.sdf`: change the floor plan or furniture here and run it again |
| `src/scene_graph_pkg/sim/worlds/home.sdf` | The home (generated, do not edit by hand) |
| `src/scene_graph_pkg/sim/worlds/home_objects.json` | True furniture positions (for evaluation) |
| `src/scene_graph_pkg/sim/models/sg_robot/` | Robot model (from my_robot in nav_sim, with an RGB-D camera added and an 8 m lidar) |
| `src/scene_graph_pkg/config/slam_home.yaml` | slam_toolbox parameters |
| `src/scene_graph_pkg/config/mapping.rviz` | RViz layout |

After changing `sim/` or `launch/`, build again:

```bash
colcon build --symlink-install --packages-select scene_graph_pkg     # in the project folder
```

### Changing the furniture or the floor plan

Edit `WALLS` and `FURNITURE` in `src/scene_graph_pkg/sim/make_home_world.py`, then:

```bash
python3 src/scene_graph_pkg/sim/make_home_world.py && colcon build --symlink-install --packages-select scene_graph_pkg
```

Furniture comes from [Gazebo Fuel](https://app.gazebosim.org/fuel/models) (downloaded to `~/.gz/fuel` the first time).
Set `label` to a class name from `CLASSES`, or to `''` for anything else (not detected, skipped in the evaluation).

---

## Topics

| Topic | Type | From → to |
|---|---|---|
| `/scan` | LaserScan | Gazebo → slam_toolbox |
| `/odom`, `/tf` | Odometry, TF | Gazebo DiffDrive → slam_toolbox, object_mapper |
| `/cmd_vel` | Twist | teleop / home_tour → Gazebo |
| `/camera/image`, `/camera/depth_image`, `/camera/camera_info` | Image, CameraInfo | Gazebo → object_mapper |
| `/map` | OccupancyGrid | slam_toolbox → RViz, map_saver |
| `/scene_graph/detections` | String (JSON) | object_mapper → scene_graph_node |
| `/scene_graph/debug_image/compressed` | CompressedImage | object_mapper → RViz (YOLO boxes + distance) |
| `/scene_graph/json` | String (JSON) | scene_graph_node → anyone (1 Hz) |
| `/scene_graph/markers` | MarkerArray | scene_graph_node → RViz |
| `/scene_graph/query` → `/scene_graph/query_result` | String | Sentence query; replies to the robot's questions also go to `/scene_graph/query` |
| `/scene_graph/dialog` | String (JSON) | scene_graph_node → chat window: what the robot says, its questions and the options |
| `/scene_graph/save` | String | any content → save now |
| `/goal_pose` | PoseStamped | scene_graph_node → navigator (the object's position, not where the robot stops) |
| `/plan`, `/scene_graph/nav_status` | Path, String | The navigator's path and status |
| `/scene_graph/stop` | String | any content → stop the robot |

## Scene graph JSON format

```json
{
  "frame_id": "map",
  "map_yaml": ".../maps/home_map.yaml",
  "objects": [
    {"id": 3, "label": "vase", "position": [3.12, 3.25, 0.0], "confidence": 0.91, "hits": 41}
  ],
  "relations": [
    {"subject": 3, "relation": "near", "object": 7, "distance": 1.6},
    {"subject": 3, "relation": "closest_to", "object": 7, "distance": 1.6}
  ]
}
```

## Current results and known limits

See sections 5 and 6 of [docs/SCENE_GRAPH_PIPELINE.md](docs/SCENE_GRAPH_PIPELINE.md) (problems we ran into, next steps; in Chinese).
The results of each experiment are in `data/runs/`.
