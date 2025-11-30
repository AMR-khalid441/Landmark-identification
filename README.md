# 3D Dental Landmark Identification System

Automated system for identifying diagnostic landmarks on 3D dental models using deep learning.

## Project Overview

This project aims to develop an intelligent system that can automatically identify and localize diagnostic landmarks on 3D dental models (PLY, STL, OBJ formats) and calculate clinical measurements with high accuracy.

### Key Features

- **Automated Landmark Detection**: Identifies 5 types of diagnostic landmarks on 3D dental models
- **High Accuracy**: Target Mean Absolute Error (MAE) < 0.5mm
- **Clinical Measurements**: Calculates inter-dental distances, arch dimensions, and cephalometric measurements
- **Robust Processing**: Handles various tooth conditions (healthy, damaged, restored, misaligned, etc.)

## Visual Reference

![Dental Landmark Types](docs/photo_2025-11-30_15-04-48.jpg)

**Figure 1: Dental Landmark Types Visualization**

This image illustrates the different types of diagnostic landmarks that the system identifies on 3D dental models:

1. **Cusp Tips** (قمم الحدبات) - Highest points on cusps of posterior teeth
2. **Incisal Edges** (حواف القواطع) - Cutting edges of anterior teeth
3. **Marginal Ridges** (الحواف الهامشية) - Raised borders of occlusal surfaces
4. **Contact Points** (نقاط التماس) - Inter-proximal contact areas
5. **Gingival Margins** (حواف اللثة) - Tooth-gingiva interface

The visualization helps understand the spatial distribution and relationships between different landmark types on the dental arch, which is crucial for accurate detection and measurement calculations.

## Project Structure

```
Landmark identification/
├── docs/                          # Documentation
│   ├── task_description.md       # Input/output specifications
│   ├── challenges_problems.md     # Technical challenges and solutions
│   ├── dataset_collection.md      # Dataset collection and annotation
│   ├── baseline_models.md         # Baseline models and pipeline
│   └── photo_2025-11-30_15-04-48.jpg  # Landmark visualization
├── data/                          # Dataset (to be created)
├── models/                        # Model implementations (to be created)
├── src/                          # Source code (to be created)
└── README.md                     # This file
```

## Documentation

Comprehensive documentation is available in the `docs/` folder:

- **[Task Description](docs/task_description.md)**: Detailed explanation of the main task, input/output specifications, and landmark types
- **[Challenges & Problems](docs/challenges_problems.md)**: Technical challenges and proposed solutions
- **[Dataset Collection](docs/dataset_collection.md)**: Dataset collection process, annotation methodology, and tooth condition classification
- **[Baseline Models](docs/baseline_models.md)**: Baseline model architectures and complete pipeline

## Quick Start

### Prerequisites

- Python 3.8+
- PyTorch or TensorFlow
- Open3D for 3D processing
- GPU recommended for training

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd "Landmark identification"

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

## Landmark Types

The system identifies the following diagnostic landmarks:

1. **Cusp Tips**: 4-5 per molar/premolar (~40-60 per arch)
2. **Incisal Edges**: 1 per incisor/canine (~6-8 per arch)
3. **Marginal Ridges**: 2 per posterior tooth (~20-28 per arch)
4. **Contact Points**: 1-2 per tooth (~14-30 per arch)
5. **Gingival Margins**: 1 per tooth (~14-32 per arch)

**Total**: ~94-158 landmarks per complete dental arch

## Dataset Requirements

The system requires diverse 3D dental models representing:

- **Healthy/Normal teeth** (40-50%)
- **Misaligned/Rotated teeth** (15-20%)
- **Damaged/Broken teeth** (10-15%)
- **Worn teeth** (10-15%)
- **Restored teeth** (10-15%)
- **Pathological conditions** (5-10%)
- **Missing teeth cases** (10-15%)
- **Other conditions** (5-10%)

*The more diverse the dataset, the better the model's generalization capability.*

## Performance Targets

- **Accuracy**: MAE < 0.5mm per landmark
- **Detection Rate**: > 90% success rate
- **Processing Time**: < 5 minutes per model
- **Generalization**: Robust performance across diverse tooth conditions

## Status

**Project Status**: Planning & Documentation Phase

- [x] Technical documentation
- [x] Dataset collection strategy
- [x] Baseline model selection
- [ ] Dataset collection
- [ ] Model implementation
- [ ] Training and evaluation
- [ ] Measurement system development


---

**Note**: This project is in active development. Documentation and code will be updated as the project progresses.

