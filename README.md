# STL2STEP

End-to-end STL to STEP reverse engineering with zero manual intervention. Combines AI powered surface classification and segmentation with OCC based geometric fitting to reconstruct B-Rep CAD models from triangle meshes.

## Pipeline

```
STL file (triangle mesh)
  │
  ├─ GAT: per-triangle 6-class classification (plane/cylinder/sphere/cone/torus/freeform)
  ├─ MLP Edge: boundary detection between adjacent triangles
  ├─ Connected Components + Area-Weighted Vote: group triangles into faces
  │
  ▼
Per-face numerical fitting:
  ├─ Plane: RANSAC + least-squares
  ├─ Cylinder: axis estimation + radius optimization
  ├─ Cone: apex + semi-angle fitting
  ├─ Sphere: center + radius least-squares
  ├─ Torus: axis + major/minor radius
  └─ Freeform: B-Spline surface interpolation via OCC
  │
  ▼
B-Rep construction → STEP file output
```

## Components

| Component | Method | Accuracy |
|-----------|--------|----------|
| Face classification | GAT (Graph Attention Network) + JK + DropEdge + SWA | 88% |
| Edge classification | MLP (4-dim features, 3-seed ensemble) | 99.3% |
| Numerical fitting | RANSAC + least-squares via pythonOCC | - |
| STEP output | OCC STEPControl_Writer | - |

## Dependencies

- pythonOCC (OpenCASCADE geometric kernel)
- PyTorch + PyTorch Geometric
- trimesh, numpy, scipy

## Status

Core AI pipeline complete. Numerical fitting and STEP output under development.

## Related

- [AiMeshGeoSegmenter](https://github.com/haiyichen001/AiMeshGeoSegmenter) - AI model training and inference pipeline

## License

MIT
