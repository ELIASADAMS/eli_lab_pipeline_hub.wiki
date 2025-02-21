# Usage

This page provides a general guide to using the eli_lab Pipeline Hub. For detailed information about specific features, please see the [eli_lab Pipeline Hub Features](elph_features) page.

**General Workflow:**

It can be found in the 3D Viewport's sidebar (press `N` to toggle the sidebar).

The eli_lab Pipeline Hub is designed to support a typical content creation workflow in Blender.  The steps below outline a common approach:

1.  **Project Setup:** Create or load a project using the [Project Presets](elph_projectpresets) feature.  This will configure Blender with the appropriate settings and file structure for your project type.

2.  **Asset Import/Creation:** Use the [Asset Management](elph_assetmanagement) system to import existing assets or create new assets within the project's directory structure. Ensure assets are named and organized according to the established conventions.

3.  **Scene Assembly:** Create and assemble scenes using linked libraries.  Organize your scene using the [Scene Management](elph_scenemanagement) tools.  This involves creating collections, naming objects, and setting up the scene hierarchy.

4.  **Lighting and Shading:** Set up lighting and shading using the [Lighting & Rendering](elph_lightningrendering) workflows.  Choose appropriate rendering settings based on the desired output.

5.  **Animation and Effects:** Animate objects and add visual effects as needed.

6.  **Performance Optimization:** Regularly optimize your scene using the [Performance Optimization](elph_performanceoptimisation) tools:
    *   Run the "Cleanup Unused Data" tool to remove orphaned data blocks.
    *   Use the "Merge by Distance" tool on complex meshes to reduce their vertex count.
    *   Monitor resource usage to identify and address performance bottlenecks (help me install psutil pls).

7.  **Data Export and Versioning:** Export your data in the desired format using the [Data Export & Versioning](elph_dataexportversioning) tools.  Create new versions of your files regularly to track your progress and prevent data loss.

8.  **Render Management:** Submit your renders to the render farm (if applicable) using the [Render Management](elph_rendermanagement) system.  Monitor the progress of your render jobs.

9.  **Task Automation:** Automate repetitive tasks using the [Task Automation](elph_taskautomation) tools.  This can include scripting, batch processing, or other automated workflows.

**Tips for Effective Use:**

*   **Follow Project Conventions:** Adhere to the naming conventions, file structures, and other standards established by the project presets.
*   **Use Linked Libraries:** Leverage linked libraries to promote reusability and consistency across scenes.
*   **Optimize Regularly:**  Make performance optimization a regular part of your workflow to prevent slowdowns and crashes.
*   **Version Your Data:** Create new versions of your files frequently to track your progress and protect against data loss.
*   **Use the Task Automation Tools:** Automate repetitive tasks to save time and reduce errors.
*   **Refer to Feature-Specific Documentation:** Consult the [eli_lab Pipeline Hub Features](elph_features) page for detailed information about each feature.