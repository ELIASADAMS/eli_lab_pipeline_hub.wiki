# Performance Optimization

The Performance Optimization feature in the eli_lab Pipeline Hub aims to provide a comprehensive set of tools and guidelines to optimize Blender scenes for performance. This includes:

*   **Scene Cleanup Tools:** Tools to remove unused data and optimize scene organization.
*   **Geometry Optimization:** Techniques to reduce polygon count and optimize mesh data.
*   **Texture Optimization:** Strategies to reduce texture size and improve texture loading.
*   **Viewport Optimization:** Settings to improve viewport performance for smoother scene navigation.
*   **Rendering Optimization:** Settings to reduce render times without sacrificing quality.
*   **Profiling Tools:** Allows to find the performance issues to optimize specifically them.

**Key Features and Functionality:**

1.  **Scene Cleanup Tools:**

    *   **Description:** Tools for removing unused data blocks (materials, textures, meshes, etc.) and organizing scene elements into logical collections. This reduces file size and improves performance.
    *   **Usage:** Access through `Pipeline Hub Menu > Optimization > Cleanup"`. Choose to clear unused data. The automated organization, can be automated from `scene management`.
    *   **Benefits:** Reduces file sizes, freeing up memory.
    *   Improves overall Blender performance.

2.  **Geometry Optimization:**

    *   **Description:** These optimization helps to make meshes simple for the PC. The options are the follows:

        *   **Decimate Modifier:** Reduces polygon count while preserving the overall shape of the mesh.
        *   **Merge by Distance:** Merges vertices that are close together, reducing the number of vertices in the scene.
    *   **Usage:** Add a `Decimate Modifier` by searching in Blender and then use the automated tools, or manually setup to a better outcome. For the other two options, access through `Pipeline Hub Menu > Optimization > Geometry`. Configure each one properly.
    *   **Benefits:** Reduces polygon count, which increases performance. Simplifies meshes.

3.  **Texture Optimization:**

    *   **Description:** Reduces texture sizes. This helps with performance on mid-range systems, or old systems that aren't optimized for great performance. The options are the follows:
        *   **Compress texture:** Change the texture for a compressed one.
        *   **Reduce texture size:** Make the texture smaller, for greater memory saving.
        *   **Bake textures for performance:** For complex cases, where it has a bunch of objects.

    *   **Usage:** Access through `Pipeline Hub Menu > Optimization > Textures`. Select which one to use.
    *   **Benefits:** Frees up Memory. Improves performance overall.

4.  **Viewport Optimization:**

    *   **Description:** A range of settings that improves the viewport by reducing the workload. The options are the follows:

        *   **Simplify:** Limit the number of subdivisions to create a easier render.
        *   **Use proxy objects:** Replace high-poly objects with simpler proxy objects.
        *   **Disable modifiers in the Viewport:** Disable modifiers during viewport navigation.
        *    **Set the render amount smaller:** Reduce render use and reduce quality for a quick render.
    *   **Usage:** Access through `Pipeline Hub Menu > Optimization > Viewport`. Tweak as needed.
    *   **Benefits:** Improved viewport performance for smoother scene navigation.

5.  **Rendering Optimization:**

    *   **Description:** Optimizes the scene for rendering. To improve time, performance. The options are the follows:
        *   **Adaptive Sampling**: Reduce the sampling where there is few movement.
        *   **Optimize light bounces:** Tweaking light properties may make better renders.

        *   **Use smaller resolution:** Decrease the resolution to improve the render time.
    *   **Usage:** Access through `Pipeline Hub Menu > Optimization > Render`. Tweak as needed.
    *   **Benefits:** Reduces render times without sacrificing quality.

6.  **Profiling Tools:**

    *   **Description:** Using Python's features, it will Profile the scene to see what causes the slowdown.
    *   **Usage:** In the console, use the pre-made snippet code and run it. Check what's the heaviest, and what the light.
    *   **Benefits:** Find what is slowing down to improve the performance.

**Workflow:**

1.  Use scene cleanup tools to remove unused data and organize scene elements.
2.  Optimize object geometry using decimation or other geometry optimization techniques.
3.  Optimize textures by reducing their resolution or converting them to a compressed format.
4.  Adjust viewport settings to improve viewport performance.
5.  Adjust render settings to reduce render times.
6.  If performance is still an issue, use the profiling tools to identify bottlenecks and optimize them.

**Best Practices:**

*   Start by optimizing the largest and most complex objects in your scene.
*   Use the viewport statistics to monitor performance and identify areas for improvement.
*   Experiment with different optimization techniques to find what works best for your scene.
*   Regularly optimize your scene throughout the production process.
*   Prioritize the optimizations in the order of importance.
*   Always have a backup of the object.

**Troubleshooting:**

*   **Slow Viewport Performance:** Optimize object geometry, reduce texture sizes, and adjust viewport settings.
*   **Long Render Times:** Optimize render settings, reduce polygon count, and simplify materials.
*   **Performance is similar**: It may be the code from your addon.

For general issues, consult the [Troubleshooting](elph_troubleshooting) page.