# ToolSequenceVerifier

**ToolSequenceVerifier** is a computer vision system that verifies whether tools are selected and used in the correct sequence during a manual process.

The system uses a custom-trained **YOLOv9** object detection model to detect tools in videos, compare their usage against a predefined sequence, and provide visual feedback when the correct or incorrect tool is selected.

It can be used for operator training, process verification, workplace safety, assembly monitoring, and instructional video analysis.

## Demo

The following example demonstrates the tool-sequence verification process:

![ToolSequenceVerifier Demo](https://github.com/user-attachments/assets/c87d2fe8-9df3-4aae-b0a2-5af2580e9d0d)

The expected tool sequence in this example is:

```text
Screwdriver → Pliers → Screwdriver → Hammer
```

## Features

* Tool detection using YOLOv9
* Configurable tool sequences
* Video and camera inference
* Region-of-interest filtering
* Visual feedback for correct and incorrect tool selections
* Support for custom-trained YOLOv9 models
* Suitable for training and industrial process verification

## Use Cases

ToolSequenceVerifier can be adapted for applications such as:

* Assembly process verification
* Manufacturing workflow monitoring
* Operator training
* Mechanical repair guidance
* Woodworking instruction
* Detection of skipped or incorrect process steps
* Workplace safety and compliance
* Instructional video analysis

## Installation

Clone the repository:

```bash
git clone https://github.com/Ahmetnasri/ToolSequenceVerifier.git
cd ToolSequenceVerifier
```

ToolSequenceVerifier is based on YOLOv9. Follow the installation instructions in the official YOLOv9 repository:

[WongKinYiu/yolov9](https://github.com/WongKinYiu/yolov9)

Install the required dependencies and make sure PyTorch is configured correctly for your selected inference device.

## Configure the Tool Sequence

The required tool sequence is defined in the `instruction.yaml` file.

Edit this file to specify the order in which the tools must be selected.

For example:

```yaml
instruction:
  - screwdriver
  - plier
  - screwdriver
  - hammer
```

The tool names in the instruction file must match the class names used by the trained YOLOv9 model.

## Run Inference

Run the tool-sequence verification script using:

```bash
python ToolSequenceVerifier.py \
  --source 6.mp4 \
  --img 640 \
  --device 0 \
  --weights best.pt \
  --xmin 0 \
  --xmax 1 \
  --ymin 0.33 \
  --ymax 0.75 \
  --instruction instruction.yaml
```

You can also run the command on a single line:

```bash
python ToolSequenceVerifier.py --source 6.mp4 --img 640 --device 0 --weights best.pt --xmin 0 --xmax 1 --ymin 0.33 --ymax 0.75 --instruction instruction.yaml
```

## Command-Line Arguments

| Argument        | Description                                                 |
| --------------- | ----------------------------------------------------------- |
| `--source`      | Path to the input video or camera source                    |
| `--img`         | Image size used during inference                            |
| `--device`      | Inference device, such as `0` for the first GPU or `cpu`    |
| `--weights`     | Path to the trained YOLOv9 model weights                    |
| `--xmin`        | Minimum normalized x-coordinate of the region of interest   |
| `--xmax`        | Maximum normalized x-coordinate of the region of interest   |
| `--ymin`        | Minimum normalized y-coordinate of the region of interest   |
| `--ymax`        | Maximum normalized y-coordinate of the region of interest   |
| `--instruction` | Path to the YAML file containing the required tool sequence |

## Region of Interest

The `xmin`, `xmax`, `ymin`, and `ymax` arguments define the region of interest in which detected tools are evaluated.

All coordinate values are normalized between `0` and `1`.

For example:

```text
xmin = 0
xmax = 1
ymin = 0.33
ymax = 0.75
```

This configuration uses the full width of the video and analyzes only the area between 33% and 75% of the image height.

Restricting the analysis to a specific region can reduce irrelevant detections and improve sequence-verification accuracy.

## Example Project Structure

```text
ToolSequenceVerifier/
├── ToolSequenceVerifier.py
├── instruction.yaml
├── best.pt
├── 6.mp4
└── README.md
```

The model weights and input video filenames may differ depending on your setup.

## How It Works

1. YOLOv9 detects tools in each video frame.
2. Detections outside the configured region of interest are ignored.
3. The detected tool is compared with the next expected tool in `instruction.yaml`.
4. The system displays feedback indicating whether the selected tool is correct.
5. After a correct selection, the verifier moves to the next step in the sequence.

## Custom Models

ToolSequenceVerifier supports custom-trained YOLOv9 models.

To use your own model:

1. Train a YOLOv9 model on the required tool classes.
2. Export or save the trained weights.
3. Pass the weights file using the `--weights` argument.
4. Update `instruction.yaml` using the exact class names from your model.

Example:

```bash
python ToolSequenceVerifier.py \
  --source input_video.mp4 \
  --weights runs/train/exp/weights/best.pt \
  --instruction instruction.yaml \
  --device 0
```

## Limitations

Detection and sequence-verification performance depend on:

* The quality and diversity of the training dataset
* Camera position and image quality
* Lighting conditions
* Tool visibility and occlusion
* Similarities between tool classes
* Confidence thresholds used during inference
* Correct configuration of the region of interest

## Acknowledgements

This project uses the YOLOv9 object detection architecture.

Special thanks to the YOLOv9 developers and contributors:

* [WongKinYiu/yolov9](https://github.com/WongKinYiu/yolov9)

## License

Please check the YOLOv9 repository for its licensing conditions before using this project commercially.

Add a license file to this repository that reflects how you want ToolSequenceVerifier to be used and distributed.
