# STL2STEP

End-to-end STL to STEP reverse engineering with zero manual intervention. Combines AI powered surface classification and segmentation with OCC based geometric fitting to reconstruct B-Rep CAD models from triangle meshes.

## Pipeline

```
STL file (triangle mesh)
  │
  ├─ GAT: per-triangle 6-class classification
  ├─ MLP Edge: boundary detection
  ├─ Connected Components + Area-Weighted Vote
  │
  ▼
Per-face numerical fitting:
  ├─ Plane: RANSAC + least-squares
  ├─ Cylinder: axis + radius optimization
  ├─ Cone: apex + semi-angle
  ├─ Sphere: center + radius LSQ
  ├─ Torus: axis + major/minor radius
  └─ Freeform: B-Spline via OCC
  │
  ▼
B-Rep construction → STEP output
```

## Components

| Component | Method | Accuracy |
|-----------|--------|----------|
| Face classification | GAT + JK + DropEdge + SWA | 88% |
| Edge classification | MLP ensemble (3-seed) | 99.3% |
| Numerical fitting | RANSAC + LSQ via pythonOCC | - |
| STEP output | OCC STEPControl_Writer | - |

## Dependencies

- pythonOCC (OpenCASCADE)
- PyTorch + PyTorch Geometric
- trimesh, numpy, scipy

## Status

Core AI pipeline complete. Numerical fitting and STEP output under development.

## Related

- [AiMeshGeoSegmenter](https://github.com/haiyichen001/AiMeshGeoSegmenter) - AI model training and inference pipeline

## License

MIT
