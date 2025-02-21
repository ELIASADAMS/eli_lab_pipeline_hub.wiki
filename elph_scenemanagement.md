# Scene Management

The Scene Management feature in the eli_lab Pipeline Hub aims to simplify working with large and complex Blender scenes. It provides:

*   **Standardized Scene Structure:** Guidelines for organizing scene elements into logical collections and hierarchies.
*   **Scene Organization Tools:** Tools for quickly creating, renaming, and rearranging collections and objects.
*   **Visibility Management:** Tools for easily controlling the visibility of objects and collections in the viewport and during rendering.
*   **Selection Tools:** Tools for quickly selecting specific types of objects or objects based on specific criteria.
*   **Linking and Grouping:** Strategies for using linked libraries and groups to manage reusable assets and reduce scene complexity.
*    **Outliner Customization:** Customizations to the Blender Outliner for more efficient scene navigation.

**Key Features and Functionality:**

1.  **Standardized Scene Structure:**

    *   **Description:** This provides a set of guidelines for how to organize the objects. For example:

        *   **Collections:**
            *   `_Characters`: Contains all character models and rigs.
            *   `_Props`: Contains all prop models.
            *   `_Environments`: Contains all environment elements.
            *   `_Light`: Contains all lights and lighting rigs.
            *   `_Cameras`: Contains all cameras.
            *   `_FX`: Contains all visual effects elements.
        *   **Naming Conventions:** All objects should be named using a consistent prefix followed by a descriptive name (e.g., `char_main_body`, `prop_table_01`).".
    *   **Usage:** When creating new scenes, adhere to these guidelines.
    *   **Benefits:** Promotes consistent scene organization, making it easier to navigate and manage complex scenes.

2.  **Scene Organization Tools:**

    *   **Description:** The eli_lab Pipeline Hub provides tools to quickly perform common scene organization tasks, such as:
        *   Creating new collections with pre-defined names.
        *   Renaming objects and collections according to the defined naming conventions.
        *   Moving objects between collections.
        *   Duplicating collections.
        *   Grouping object to improve ease of use.
    *   **Usage:** Access the scene organization tools through the "Pipeline Hub Menu > Scene Management". Select the collection and chose an action.
    *   **Benefits:** Saves time and reduces the risk of errors during scene organization.

3.  **Visibility Management:**

    *   **Description:** Provides quick and easy ways to control the visibility of objects and collections.
    *   **Usage:** Provides functions to hide an unhide the collections and objects. " > Visibility".
    *   **Benefits:** Improves viewport performance, allowing artists to focus on specific parts of the scene. Simplifies scene navigation by hiding unnecessary elements.

4.  **Selection Tools:**

    *   **Description:** Allows users to quickly select specific types of objects or objects based on certain criteria. Examples:
        *   Select all lights in the scene.
        *   Select all objects in a specific collection.
        *   Select all objects with a specific material.
    *   **Usage:** Access the selection tools through the "Pipeline Hub Menu > Scene Management > Select".
    *   **Benefits:** Saves time and reduces the risk of errors during object selection.

5.  **Linking and Grouping:**

    *   **Description:** Encourages the use of linked libraries (see [Linked Libraries](elph_linkedlibraries)) and groups to manage reusable assets and reduce scene complexity.
    *   **Usage:** Link assets from the asset library into your scene instead of duplicating them. Use groups to organize related objects into logical units. See `elph_linkedlibraries.md` for instructions.
    *   **Benefits:** Reduces file sizes, simplifies updates, and promotes consistency across projects.

6.  **Outliner Customization:**

    *   **Description:** Customizes the Blender Outliner to improve scene navigation and management. This may include:
        *   Custom icons for different types of objects.
        *   Color-coding for collections and objects.
        *   Custom filters for quickly finding specific elements.
        *   Drag and drop organization.
    *   **Usage:** This is an automatic customization. No action is needed.
    *   **Benefits:** Improves scene navigation and reduces visual clutter.

**Workflow:**

1.  When creating a new scene, follow the standardized scene structure.
2.  Use the scene organization tools to quickly create, rename, and rearrange collections and objects.
3.  Use the visibility management tools to control the visibility of objects and collections in the viewport.
4.  Use the selection tools to quickly select specific types of objects.
5.  Use linked libraries and groups to manage reusable assets and reduce scene complexity.
6.  Take advantage of the Outliner customizations to improve scene navigation.

**Best Practices:**

*   Adhere to the standardized scene structure guidelines.
*   Use descriptive names for objects and collections.
*   Organize your scene logically and consistently.
*   Use the visibility management tools to hide unnecessary elements.
*   Take advantage of the selection tools to quickly select specific types of objects.
*   Use linked libraries and groups to manage reusable assets and reduce scene complexity.
*   Regularly review your scene organization to ensure that it is easy to navigate and manage.

**Troubleshooting:**

*   **Scene is Too Slow:** use proxy objects, reduce viewport draw settings, optimize object geometry.
*   **Difficult to Find Objects:** [Troubleshooting steps - use the Outliner search function, review collection and object naming, use selection tools.]
*   **Objects Disappear When Rendering:** check visibility settings, ensure objects are in renderable collections.

For general issues, consult the [Troubleshooting](elph_troubleshooting) page.