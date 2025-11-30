# Dataset Collection and Annotation

This document describes the dataset structure, labels, annotation format, and collection strategy for the 3D dental landmark identification system.

---

## 1. What Are the Data Labels? (الـ Labels الأساسية)

### Overview

Our dataset uses **two types of labels**:

1. **Landmark Labels**: What we're detecting (the diagnostic points)
2. **Tooth Condition Labels**: Where/context we're detecting them (the tooth state)

### 1.1 Landmark Labels (What We Detect)

These are the **diagnostic points** we want the model to identify on teeth.

#### Primary Landmark Types (5 Types)

1. **Cusp Tips** (قمم الحدبات) - `cusp_tip`
2. **Incisal Edges** (حواف القواطع) - `incisal_edge`
3. **Marginal Ridges** (الحواف الهامشية) - `marginal_ridge`
4. **Contact Points** (نقاط التماس) - `contact_point`
5. **Gingival Margins** (حواف اللثة) - `gingival_margin`

#### Sub-Type Labels (For Better Generalization)

Each primary type has **sub-types** to be more specific:

**Cusp Tips Sub-Types**:
- `cusp_tip_mb` (mesio-buccal)
- `cusp_tip_db` (disto-buccal)
- `cusp_tip_ml` (mesio-lingual)
- `cusp_tip_dl` (disto-lingual)
- `cusp_tip_central` (central/accessory)
- `cusp_tip_buccal` (premolar buccal)
- `cusp_tip_lingual` (premolar lingual)

**Incisal Edges Sub-Types**:
- `incisal_edge_central_incisor`
- `incisal_edge_lateral_incisor`
- `incisal_edge_canine`

**Marginal Ridges Sub-Types**:
- `marginal_ridge_mesial`
- `marginal_ridge_distal`

**Contact Points Sub-Types**:
- `contact_point_mesial`
- `contact_point_distal`
- `contact_point_terminal`

**Gingival Margins Sub-Types**:
- `gingival_margin_buccal` (primary)
- `gingival_margin_lingual`
- `gingival_margin_mesial`
- `gingival_margin_distal`

**Total**: ~20+ landmark sub-types

### 1.2 Tooth Condition Labels (Where We Detect)

These describe the **state/condition** of the tooth where the landmark is located.

**10 Tooth Condition Types**:

1. **Healthy** - Normal, intact teeth
2. **Misaligned** - Rotated or malpositioned teeth
3. **Damaged** - Broken or fractured teeth
4. **Worn** - Worn down teeth (attrition/erosion)
5. **Restored** - Teeth with fillings, crowns, or restorations
6. **Pathological** - Teeth with caries or defects
7. **Missing** - Cases with missing teeth
8. **Supernumerary** - Extra teeth
9. **Impacted** - Partially erupted teeth
10. **Primary** - Baby teeth (deciduous)

---

## 2. How Labels Appear in Annotations

### 2.1 Annotation Format

Each landmark annotation includes:

```json
{
  "landmark_id": "landmark_001",
  "landmark_type": "cusp_tip",              // Primary type
  "landmark_subtype": "cusp_tip_mb",        // Sub-type
  "tooth_condition": "healthy",             // Tooth condition
  "coordinates": {
    "x": 12.345,
    "y": 8.123,
    "z": 15.678
  },
  "tooth": {
    "tooth_id": "tooth_16",
    "tooth_type": "first_molar"
  },
  "confidence": 0.95
}
```

### 2.2 Complete Annotation File Structure

```json
{
  "model_id": "patient_001_upper",
  "annotation_date": "2024-01-20",
  "annotator_id": "expert_001",
  
  "landmarks": [
    {
      "landmark_id": "landmark_001",
      "landmark_type": "cusp_tip",
      "landmark_subtype": "cusp_tip_mb",
      "tooth_condition": "healthy",
      "coordinates": { "x": 12.345, "y": 8.123, "z": 15.678 },
      "tooth": { "tooth_id": "tooth_16", "tooth_type": "first_molar" },
      "confidence": 0.95
    },
    {
      "landmark_id": "landmark_002",
      "landmark_type": "cusp_tip",
      "landmark_subtype": "cusp_tip_mb",
      "tooth_condition": "restored",
      "coordinates": { "x": 11.234, "y": 7.890, "z": 14.567 },
      "tooth": { "tooth_id": "tooth_15", "tooth_type": "second_premolar" },
      "confidence": 0.88,
      "notes": "MB cusp tip on crowned tooth"
    }
  ],
  
  "statistics": {
    "total_landmarks": 94,
    "landmarks_by_type": {
      "cusp_tip": 45,
      "incisal_edge": 8,
      "marginal_ridge": 24,
      "contact_point": 12,
      "gingival_margin": 16
    }
  }
}
```

### 2.3 CSV Format (Alternative)

```csv
landmark_id,landmark_type,landmark_subtype,tooth_condition,x,y,z,tooth_id,confidence
landmark_001,cusp_tip,cusp_tip_mb,healthy,12.345,8.123,15.678,tooth_16,0.95
landmark_002,cusp_tip,cusp_tip_mb,restored,11.234,7.890,14.567,tooth_15,0.88
```

---

## 3. Dataset Allocation and Balance

### 3.1 The Key Principle

**Every landmark sub-type must be annotated on every tooth condition type!**

This creates a **balanced dataset** where the model learns to detect each landmark type in all possible tooth conditions.

### 3.2 Dataset Balance Table

The goal is to have examples of each **landmark sub-type × tooth condition** combination:

| Landmark Sub-Type | Healthy | Misaligned | Damaged | Worn | Restored | Pathological | Missing | Supernumerary | Impacted | Primary | **Total** |
|-------------------|---------|------------|---------|------|----------|--------------|---------|---------------|----------|---------|-----------|
| **cusp_tip_mb** | 50 | 30 | 20 | 25 | 30 | 10 | 15 | 5 | 8 | 7 | **200+** |
| **cusp_tip_db** | 50 | 30 | 20 | 25 | 30 | 10 | 15 | 5 | 8 | 7 | **200+** |
| **cusp_tip_ml** | 50 | 30 | 20 | 25 | 30 | 10 | 15 | 5 | 8 | 7 | **200+** |
| **cusp_tip_dl** | 50 | 30 | 20 | 25 | 30 | 10 | 15 | 5 | 8 | 7 | **200+** |
| **incisal_edge_central** | 40 | 25 | 15 | 20 | 25 | 8 | 10 | 3 | 5 | 5 | **156+** |
| **incisal_edge_lateral** | 40 | 25 | 15 | 20 | 25 | 8 | 10 | 3 | 5 | 5 | **156+** |
| **incisal_edge_canine** | 40 | 25 | 15 | 20 | 25 | 8 | 10 | 3 | 5 | 5 | **156+** |
| **marginal_ridge_mesial** | 40 | 25 | 15 | 20 | 25 | 8 | 10 | 3 | 5 | 5 | **156+** |
| **marginal_ridge_distal** | 40 | 25 | 15 | 20 | 25 | 8 | 10 | 3 | 5 | 5 | **156+** |
| **contact_point_mesial** | 30 | 20 | 12 | 15 | 20 | 6 | 8 | 2 | 4 | 3 | **120+** |
| **contact_point_distal** | 30 | 20 | 12 | 15 | 20 | 6 | 8 | 2 | 4 | 3 | **120+** |
| **gingival_margin_buccal** | 40 | 25 | 15 | 20 | 25 | 8 | 10 | 3 | 5 | 5 | **156+** |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |

**Result**: Balanced dataset with no missing combinations!

### 3.3 Balance Requirements

#### Minimum Requirements:
- **Per Sub-Type**: At least 50-100 total examples
- **Per Combination**: At least 5-10 examples per (sub-type × condition)
- **Per Condition**: All 5 primary landmark types represented

#### Target Requirements:
- **Per Sub-Type**: 200+ total examples
- **Per Combination**: 20+ examples per (sub-type × condition)
- **Per Condition**: All sub-types represented

### 3.4 Why This Balance Matters

**Without Balance**:
- Model trained only on `cusp_tip_mb` from healthy teeth
- Model learns: "MB cusp tip = only on healthy teeth"
- **Fails** when it sees MB cusp tip on worn/damaged/restored teeth
- **Poor generalization**

**With Balance**:
- Model trained on `cusp_tip_mb` from ALL 10 tooth conditions
- Model learns: "MB cusp tip can exist in various conditions"
- **Works** on any tooth condition
- **Excellent generalization**

**Mathematical Representation**:
```
Total Training Examples = 
    (Number of Landmark Sub-Types) × (Number of Tooth Conditions) × (Examples per Combination)
    
Example:
    = (20+ sub-types) × (10 conditions) × (20 examples)
    = 20 × 10 × 20 = 4,000+ training examples
```

---

## 4. Collection Strategy

### 4.1 Collection Phases

#### Phase 1: Essential Coverage (Weeks 1-4)
- Focus on most common combinations:
  - Healthy teeth (all landmark types)
  - Misaligned teeth (all landmark types)
  - Restored teeth (all landmark types)
- Target: 50+ examples per essential combination

#### Phase 2: Complete Coverage (Weeks 5-8)
- Add remaining tooth conditions:
  - Damaged, Worn, Pathological
  - Missing teeth cases
- Target: 20+ examples per combination

#### Phase 3: Corner Cases (Weeks 9-12)
- Rare conditions:
  - Supernumerary, Impacted, Primary dentition
- Target: 5-10 examples per combination

### 4.2 Annotation Workflow

1. **Select Model**: Choose a 3D dental model
2. **Identify Conditions**: Classify tooth conditions in the model
3. **Annotate Landmarks**: For each tooth:
   - Identify tooth condition
   - Mark all applicable landmarks
   - Record: landmark_type, landmark_subtype, tooth_condition, coordinates
4. **Verify Balance**: Check if annotation fills gaps in balance table
5. **Save Annotation**: Store in JSON/CSV format

### 4.3 Quality Control

- **Inter-Annotator Agreement**: Multiple experts annotate same subset
- **Validation**: Check coordinates are on tooth surface
- **Completeness**: Ensure all expected landmarks are marked
- **Balance Check**: Verify all combinations are covered

---

## 5. Dataset Structure

### 5.1 Directory Organization

```
dataset/
├── raw/
│   ├── model_001/
│   │   ├── model_001.ply
│   │   └── model_001_metadata.json
│   └── ...
├── annotations/
│   ├── model_001/
│   │   ├── model_001_landmarks.json
│   │   └── model_001_landmarks.csv
│   └── ...
└── splits/
    ├── train.txt
    ├── val.txt
    └── test.txt
```

### 5.2 Metadata Format

```json
{
  "model_id": "patient_001_upper",
  "source_id": "clinic_A",
  "collection_date": "2024-01-15",
  "arch_type": "upper",
  "file_format": "PLY",
  "tooth_count": 16,
  "dentition_type": "permanent",
  "quality_score": 0.85
}
```

---

## 6. Summary

### What We Have:

1. **Landmark Labels**: 5 primary types → 20+ sub-types
2. **Tooth Condition Labels**: 10 condition types
3. **Annotation Format**: JSON/CSV with all label information
4. **Balance Table**: Ensures all combinations are covered
5. **Collection Strategy**: Phased approach to achieve balance

### The Goal:

Create a **balanced, labeled dataset** where:
- Every landmark sub-type is represented
- Every tooth condition is represented
- Every combination (sub-type × condition) has examples
- Model learns to generalize across all conditions

### Result:

A robust dataset ready for **supervised learning** that will enable the model to detect landmarks accurately regardless of tooth condition!

---

**Key Takeaway**: 
- **Labels** = What we detect (landmark types) + Where we detect them (tooth conditions)
- **Balance** = Every combination must be represented
- **Generalization** = Model works on all conditions because it saw them all during training
