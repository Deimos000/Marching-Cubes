# Marching Cubes & Tetrahedrons in Unity

This project is a Unity-based implementation of the Marching Cubes and Marching Tetrahedrons algorithms for procedural mesh generation. It provides a solid foundation for creating 3D surfaces from voxel data, commonly used for procedural terrain, medical imaging, and other applications.

The core logic has been extracted into the `MarchingCubesProject` directory for clarity and ease of use.

## How to Use

The `Example.cs` script demonstrates how to use the Marching Cubes or Marching Tetrahedrons algorithm to generate a mesh from procedural noise. Here's a breakdown of the process:

1.  **Choose an Algorithm:**
    -   `MarchingCubes`: Faster and generates fewer vertices.
    -   `MarchingTetrahedron`: Slower but can produce more accurate representations of the surface.

2.  **Create Voxel Data:**
    The `VoxelArray` class is used to store the 3D grid of scalar values (voxels). You can fill this array with data from any source, such as:
    -   Procedural noise (as in the example)
    -   Mathematical functions
    -   3D scans (e.g., MRI data)

3.  **Generate the Mesh:**
    -   Instantiate either `MarchingCubes` or `MarchingTertrahedron`.
    -   Set the `Surface` property. This value determines the threshold at which the surface is generated. For noise values ranging from -1 to 1, a surface level of 0.0 is a good starting point.
    -   Call the `Generate` method, passing in the voxel data and lists to store the resulting vertices and indices.

4.  **Create the Mesh in Unity:**
    -   The generated vertices and indices can be used to create a new `Mesh` object in Unity.
    -   For smoother lighting, you can calculate normals based on the voxel data using the `VoxelArray.GetNormal()` method.

## Integrating with a Voxel Engine

This project provides the core **meshing algorithm** for a voxel engine but is **not a complete voxel engine itself**. A full voxel engine requires several other components to manage the world, data, and rendering.

To build a voxel engine using this Marching Cubes implementation, you would need to create:

1.  **A Chunking System:**
    -   Divide the world into a grid of "chunks" (e.g., 32x32x32 voxels).
    -   Each chunk would manage its own voxel data and have its own `Mesh` object.
    -   This is essential for handling large worlds and for dynamic loading/unloading of terrain.

2.  **Voxel Data Management:**
    -   A way to store and access voxel data for the entire world, not just a single array. This could be a dictionary mapping chunk coordinates to voxel data arrays, or a more complex data structure.
    -   Methods for modifying voxel data at runtime (e.g., for building or digging).

3.  **A World Controller/Manager:**
    -   A central script that determines which chunks should be active around the player.
    -   It would be responsible for creating new chunks, telling them to generate their mesh using this algorithm, and destroying chunks that are too far away.
    -   When a voxel is modified, this manager would identify the affected chunk and tell it to regenerate its mesh.

In summary, you can think of this project as the "renderer" for your voxel data. You will need to build the systems that store, manage, and decide *what* and *when* to render.

## Suggestions for Improvement & New Features

While this implementation is a great starting point, here are several suggestions to make it more efficient, powerful, and ready for production use:

### Performance Optimizations

1.  **Vertex Welding:**
    -   **Problem:** The current implementation generates one vertex for each triangle index, resulting in a lot of duplicate vertices at shared positions. This increases memory usage and can negatively impact rendering performance.
    -   **Solution:** Implement a "vertex welding" or "vertex sharing" system. Before adding a new vertex to the mesh, check if a vertex at the same position already exists. If it does, reuse its index. A dictionary or a hash map can be used to store vertices and their indices for efficient lookups.

2.  **Multithreading with the C# Job System:**
    -   **Problem:** Generating a large voxel array and mesh can be computationally expensive and may cause the main thread to freeze, leading to a poor user experience.
    -   **Solution:** Use Unity's C# Job System to move the voxel generation and mesh creation to background threads. This will keep the application responsive, especially when generating large or complex meshes. The `Generate` method can be adapted to run within a job.

3.  **GPU-Based Generation with Compute Shaders:**
    -   **Problem:** For very large-scale or real-time applications, even a multithreaded CPU approach can be a bottleneck.
    -   **Solution:** Port the entire Marching Cubes algorithm to a compute shader. The GPU can process the voxels in parallel at a much higher speed than the CPU. This is the preferred approach for high-performance applications.

### New Features

1.  **Chunking System for Large Worlds:**
    -   **Problem:** Generating a single, massive mesh for a large world is not feasible due to memory limitations and performance issues.
    -   **Solution:** Implement a chunking system. Divide the world into a grid of smaller, manageable chunks. Generate a separate mesh for each chunk. This allows for:
        -   **Level of Detail (LOD):** Generate high-resolution meshes for chunks near the camera and lower-resolution meshes for distant chunks.
        -   **Dynamic Loading/Unloading:** Load and unload chunks as the player moves through the world, enabling theoretically infinite terrain.

2.  **Real-Time Voxel Editing:**
    -   **Problem:** The current system generates a static mesh. Many applications (e.g., games with destructible terrain) require the ability to modify the voxels at runtime.
    -   **Solution:** Create a system to update the voxel data and regenerate the affected mesh chunks in real-time. When a voxel's value changes, you only need to regenerate the mesh for the chunk (and potentially its immediate neighbors) that contains the modified voxel.

3.  **UV Coordinate Generation for Texturing:**
    -   **Problem:** The generated mesh lacks UV coordinates, making it difficult to apply textures correctly.
    -   **Solution:** Generate UV coordinates for each vertex. A common technique for procedural meshes is **triplanar mapping**, which projects a texture from three different planes (X, Y, and Z) and blends them based on the vertex normal. This avoids the stretching and distortion that can occur with standard UV unwrapping on complex procedural geometry.