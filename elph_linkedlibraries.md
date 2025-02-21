# Linked Libraries

The Linked Libraries feature in the eli_lab Pipeline Hub provides a standardized system for linking assets from external `.blend` files into your current scene. This allows you to use the same asset in multiple scenes without duplicating the data. When the source asset is updated, all scenes that link to it will automatically reflect those changes.

**Key Benefits:**

*   **Reusability:** Use the same assets across multiple projects and scenes.
*   **Consistency:** Ensure that all instances of an asset are identical.
*   **Reduced File Sizes:** Avoid duplicating asset data in each scene file.
*   **Simplified Updates:** Update an asset once, and all linked instances will automatically update.
*   **Improved Collaboration:** Allow multiple artists to work on different aspects of a project simultaneously, without interfering with each other's work.

**How Linked Libraries Work in the eli_lab Pipeline Hub:**

The eli_lab Pipeline Hub streamlines the process of working with linked libraries by:

1.  **Standardized Asset Library:** Providing a centralized location for storing and managing reusable assets (see [Asset Management](elph_assetmanagement)).

2.  **Automated Linking:** Offering tools to easily link assets from the asset library into your current scene.

3.  **Version Control Integration:** Integrating with the project's version control system (if used) to manage asset updates and revisions (see [Data Export & Versioning](elph_dataexportversioning)).

4.  **Proxy Object Support:** Generating simplified proxy objects for linked assets to improve viewport performance in complex scenes.

**Usage:**

1.  **Access the Linking Tool:** Access the Linked Library tool through the [Describe the UI element - e.g., "Pipeline Hub Menu > Linked Libraries > Link Asset"].

2.  **Browse the Asset Library:** The tool will open a browser window that displays the assets available in the standardized asset library (managed by the [Asset Management](elph_assetmanagement) feature).

3.  **Select the Asset:** Select the asset you want to link.

4.  **Configure Linking Options:**
    *   linking the entire object or specific data blocks (e.g., mesh, material, animation)?
    *   Creating a proxy object?

5.  **Link the Asset:** Click the "Link" button to link the asset into your scene.

6.  **Position and Transform:** Position and transform the linked asset as needed.

**Workflow Considerations:**

*   **Asset Naming Conventions:** Adhere to the established naming conventions for assets in the library to ensure proper linking and organization.
*   **Library Structure:** Organize the asset library logically to make it easy to find and link assets.
*   **Proxy Objects:** Use proxy objects for complex linked assets to improve viewport performance.

**Best Practices:**

*   **Centralized Asset Management:** Store all reusable assets in the centralized asset library.
*   **Consistent Naming:** Use consistent naming conventions for assets to simplify linking and management.
*   **Version Control:** Integrate linked libraries with the project's version control system to manage asset updates and revisions.
*   **Minimize Data Duplication:** Avoid duplicating data in linked assets. Use data overrides or drivers to create variations of assets within a scene.
*    **Avoid Circular Dependencies:** Be careful not to create circular dependencies between linked assets.
*   **Update Regularly:** Regularly update your linked libraries to ensure you have the latest versions of the assets.

**Troubleshooting:**

*   **Linked Asset Not Updating:** Check file paths, ensure the linked file is saved, etc.
*   **Missing Assets:** File path is broken?
*   **Performance Issues:** Memory Leak? Using proxy objects?

For general issues, consult the [Troubleshooting](elph_troubleshooting) page.