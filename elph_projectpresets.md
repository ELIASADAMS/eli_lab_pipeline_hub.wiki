# Project Presets

The Project Presets feature in the eli_lab Pipeline Hub provides a way to quickly create new Blender projects with pre-defined settings and structures. This includes:

*   **Pre-Configured Settings:** Default settings for render engine, resolution, frame rate, and other project-specific parameters.
*   **Standardized Directory Structure:** A pre-defined directory structure for organizing project files, assets, and renders.
*   **Pre-Installed Add-ons:** Automatically installs and enables necessary add-ons for the project type.
*   **Custom Templates:** Project-specific templates for commonly used scene types.
*   **Style Guides:** Guidelines for artists to follow in order to ensure consistency across the project.

**Key Features and Functionality:**

1.  **Pre-Configured Settings:**

    *   **Description:** Each project preset includes a set of pre-configured settings optimized for a specific project type (e.g., animation, VFX, architectural visualization). This ensures consistent settings across all projects of the same type.
    *   **Usage:** When creating a new project, select the appropriate preset. All of the settings will be loaded automatically.
    *   **Benefits:** Saves time configuring settings manually. Guarantees consistent settings across all projects.

2.  **Standardized Directory Structure:**

    *   **Description:** Each project preset defines a standardized directory structure for organizing project files, assets, and renders. This ensures that all project files are organized in a consistent manner, making it easier to find and manage them. For example:

        ```
        ProjectName/
        ├── assets/
        │   ├── characters/
        │   ├── props/
        │   ├── environments/
        │   └── textures/
        ├── scenes/
        ├── renders/
        ├── scripts/
        └── docs/
        ```
    *   **Usage:** When creating a new project, the directory structure is created automatically based on the selected preset.
    *   **Benefits:** Easier project navigation and organization. Streamlines collaboration and file sharing.

3.  **Pre-Installed Add-ons:**

    *   **Description:** Each project preset can automatically install and enable necessary add-ons for the project type. This ensures that all artists have the required tools available.
    *   **Usage:** When creating a new project, the add-ons are installed automatically.
    *   **Benefits:** Saves time installing and enabling add-ons manually. Ensures that all artists have the required tools.

4.  **Custom Templates:**

    *   **Description:** Project presets can include custom templates for commonly used scene types (e.g., character setup, environment building, lighting setup). These templates provide a starting point for creating new scenes, saving time and effort.

    *   **Benefits:** Saves time creating new scenes. Provides a consistent starting point for all scenes of the same type.

5.  **Style Guides:**

    *   **Description:** Project presets can include links to style guides that provide guidelines for artists to follow. These guidelines can cover topics such as:
        *   Naming conventions
        *   File organization
        *   Modeling standards
        *   Texturing standards
        *   Lighting standards
        *   Animation guidelines
    *   **Usage:** Users are recommended to follow the style guides, so the project has consistency.
    *   **Benefits:** Improved consistency and quality across projects.

**Workflow:**

1.  Open Blender.
2.  Create a new project.
3.  Choose the appropriate project preset from the available options.
4.  The project will be created with the pre-configured settings, directory structure, and pre-installed add-ons.
5.  Follow the guidelines in the style guide to create content for the project.
6.  Work as usual, knowing all the other steps are automated.

**Best Practices:**

*   Create project presets for all common project types.
*   Include clear and concise style guides with each project preset.
*   Keep the project presets up-to-date with the latest best practices and tools.
*   Get feedback from users on the project presets and iterate based on their suggestions.
*   Don't change the settings while starting a new project.

**Troubleshooting:**

*   **Presets not loading:** Restart Blender.
*   **Missing add-ons:** Install all of the needed add-ons.
*   **Settings missing:** Check if all the settings are supported for the recent versions.
*   **Crashing after pressing the project** It might be a large project loading for a low-end PC.

For general issues, consult the [Troubleshooting](elph_troubleshooting) page.