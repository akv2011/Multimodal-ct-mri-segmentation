
## What is this project?

This project implements the Adaptive Quaternion Cross Fusion Network (AQCF Net) for multimodal medical image segmentation. The system combines CT and MRI data to perform accurate 3D segmentation of medical structures using advanced quaternion based neural networks.

The AQCF Net uses quaternion mathematics to effectively fuse information from both CT and MRI modalities, providing better segmentation results than single modality approaches. The network includes attention mechanisms and quaternion convolutions to capture complex spatial relationships in medical imaging data.

## Key Features

- **Multimodal fusion**: Combines CT and MRI data for enhanced segmentation accuracy
- **Quaternion networks**: Uses quaternion convolutions for better spatial feature representation  
- **Attention mechanisms**: Includes quaternion attention gates for focused feature processing
- **3D processing**: Handles full 3D volumetric medical images
- **MONAI integration**: Built on the Medical Open Network for AI framework

## Requirements

Install the required packages:

```bash
pip install -r requirements.txt
```

You also need the quaternion layers module. Set the `QUATNET_PATH` environment variable to point to the directory containing the quaternion layers implementation.

## Dataset Format

The system expects medical imaging data in NIfTI format (.nii or .nii.gz) organized according to the Medical Segmentation Decathlon format. Your dataset should include:

- CT images
- MRI images  
- Corresponding segmentation labels
- A dataset.json file describing the data structure

## Configuration

Key parameters can be set via environment variables or modified in `config.py`:

- `OUTPUT_DIR`: Directory for saving results (default: ./output)
- `BATCH_SIZE`: Training batch size (default: 1)
- `NUM_EPOCHS`: Number of training epochs (default: 50)
- `LEARNING_RATE`: Learning rate (default: 1e-5)
- `ROI_SIZE`: Region of interest size for processing (default: 256,256,16)

## Usage

### Basic Training

Run the complete training pipeline:

```bash
python main.py --data_dir /path/to/your/dataset --dataset_json dataset.json
```

### Custom Training

For more control over the training process:

```bash
python train.py
```

The training script will:
1. Load and preprocess CT and MRI data
2. Create separate data loaders for each modality
3. Train the AQCF Net model with quaternion fusion
4. Save checkpoints and validation results
5. Generate segmentation predictions

## Model Architecture

The AQCF Net consists of:

- **Quaternion Encoder**: Processes input images using quaternion convolutions
- **Cross Fusion Module**: Fuses CT and MRI features using quaternion operations
- **Attention Gates**: Focus on relevant anatomical regions
- **Quaternion Decoder**: Generates final segmentation masks

## Output

The system produces:
- Trained model checkpoints
- Validation metrics and curves
- Segmented medical images
- Performance statistics

## Technical Details

- Built with PyTorch and MONAI
- Supports CUDA acceleration when available
- Uses sliding window inference for large volumes
- Implements data augmentation for robust training
- Includes comprehensive logging and monitoring

## Getting Started

1. Prepare your CT and MRI dataset in the required format
2. Install dependencies from requirements.txt
3. Set up the quaternion layers module
4. Configure paths and parameters
5. Run the training pipeline

This implementation provides a complete solution for multimodal medical image segmentation using state of the art quaternion neural networks.