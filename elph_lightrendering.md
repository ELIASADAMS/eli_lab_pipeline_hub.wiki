# Lighting & Rendering

The eli_lab Pipeline Hub provides a standardized approach to lighting and rendering, ensuring consistent results and optimizing render times. Key aspects include:

*   **Pre-Configured Lighting Rigs:** Ready-to-use lighting setups for various scenarios (e.g., interior, exterior, character lighting).
*   **Material Library:** A collection of pre-made, optimized materials for common surfaces and objects (see [Asset Management](elph_assetmanagement)).
*   **Rendering Templates:** Pre-configured render settings for different output formats and quality levels.
*   **Render Engine Support:** Clear guidelines on supported render engines (e.g., Cycles, Eevee) and optimal settings.

**Key Features and Functionality:**

1.  **Pre-Configured Lighting Rigs:**

    *   **Description:** Provides pre-made lighting rigs, typically using three-point lighting setups. This allows to start with a basic lighting that can be easily updated.
    *   **Usage:** Access the pre-configured lighting rigs through the "Pipeline Hub Menu > Lighting > Insert Lighting Rig". Select the appropriate type of lighting.
    *   **Benefits:** Saves time setting up lighting from scratch and enforces a degree of consistency.

2.  **Material Library:**

    *   **Description:** The Material Library (managed through [Asset Management](elph_assetmanagement)) offers a collection of optimized materials.
    *   **Usage:** Browse and apply materials from the Asset Library to objects in your scene. See [Asset Management](elph_assetmanagement) for details.
    *   **Benefits:** Ensures consistent material appearance and reduces the need to create materials from scratch.

3.  **Rendering Templates:**

    *   **Description:** These pre-configured render settings ensure consistent output quality and efficient render times. They include settings for resolution, sampling, ray tracing, and other rendering parameters.
    *   **Usage:** Access Rendering Templates [Describe where]. Select a rendering template.
    *   **Benefits:** Saves time configuring render settings and ensures consistent output.

4.  **Render Engine Support:**

    *   **Description:** [Describe the recommended render engine - e.g., "Cycles for photorealistic rendering, Eevee for real-time previews."]. Also clearly mention if specific render engines are *not* supported. [If there are custom setting for each engine, add them here.]
    *   **Usage:** [Where, i.e., "In the Render Properties panel, select your render engine."]. [Make sure there are no conflicting addons.]
    *   **Benefits:** Optimized render settings and avoid errors.

5.  **Compositing Setup:**

    *   **Description:** Basic compositing setups are made to enhance the final renders. Basic color correction, and glow effects.
    *   **Usage:** Create a compositing setup by pressing `[create a setup by pressing]`. The configuration will be available by clicking `compositing`, and the node tree should be ready to configure.
    *   **Benefits:** Improve the final renders with minimal effort.

**Workflow:**

1.  Import or create your scene.
2.  Apply materials from the Material Library (see [Asset Management](elph_assetmanagement)).
3.  Add a pre-configured lighting rig.
4.  Adjust lighting and materials to achieve the desired look.
5.  Select a Rendering Template based on your desired output.
6.  Render the scene.
7.  Adjust the compositing to improve the final renders.

**Best Practices:**

*   Use pre-configured lighting rigs and rendering templates to ensure consistency.
*   Optimize your scene for rendering to minimize render times.
*   Use the recommended render engine for your desired output.
*   Follow the guidelines for material creation and application.

**Troubleshooting:**

*   **Long Render Times:** Reduce sampling, optimize materials, simplify geometry.
*   **Incorrect Lighting:** [Check light placement, intensity, and shadow settings.
*   **Material Issues:** Check material settings, textures, and UV mapping.

For general issues, consult the [Troubleshooting](elph_troubleshooting) page.