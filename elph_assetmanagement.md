# Asset Management

The Asset Management feature in the eli_lab Pipeline Hub provides a centralized and structured system for managing reusable assets. This includes:

*   **Asset Library:** A dedicated directory structure where all assets are stored. This structure provides a consistent organizational framework.
*   **Asset Metadata:** Asset information (metadata) such as author, creation date, keywords, tags, and a description is stored along with each asset.
*   **Asset Browsing and Search:** A tool for browsing and searching the asset library based on various criteria (keywords, tags, file types, etc.).
*   **Asset Versioning:** Integration with the version control system (if used) to track changes to assets.
*   **Asset Previews:** Generation of thumbnails and previews for quick identification of assets.
*   **Asset Tagging and Categorization:** Ability to tag and categorize assets for easier searching and filtering.
*   **Asset Export and Import:** Tools for exporting and importing assets to and from the library.

**Key Features and Functionality:**

1.  **Asset Library Structure:**

    *   **Description:** The asset library follows a specific directory structure to ensure consistency and organization. [Describe your directory structure in detail. Examples:]
        *   `.../Assets/` (Top-level directory)
            *   `Characters/`
                *   `Humanoid/`
                    *   `Character_Name.blend`
                    *   `Character_Name_Preview.png`
                    *   `Character_Name.json` (Metadata)
                *   `Creatures/`
            *   `Props/`
            *   `Environments/`
            *   `Materials/`
            *   `Textures/`
            *   `…`

    *   **Benefits:**
        *   Consistent asset organization.
        *   Easier asset discovery.
        *   Improved collaboration.
        *   Simplified linking to assets.

2.  **Asset Metadata:**

    *   **Description:** Each asset is accompanied by metadata, providing information about the asset, such as:
        *   **Asset Name:** The name of the asset.
        *   **Author:** The creator of the asset.
        *   **Creation Date:** The date the asset was created.
        *   **Description:** A brief description of the asset.
        *   **Keywords/Tags:** Keywords and tags that can be used to search for the asset.
        *   **File Type:** The file type of the asset (e.g., `.blend`, `.fbx`, etc).

    *   **Benefits:**
        *   Makes assets easier to find and understand.
        *   Provides useful information about the asset.
        *   Facilitates collaboration by providing information about the asset's origin.

3.  **Asset Browsing and Search:**

    *   **Description:** The Asset Browsing and Search tool provides a user-friendly interface for browsing and searching the asset library.
    *   **Usage:**

    *   **Benefits:**
        *   Quickly find the assets you need.
        *   Browse and discover assets.
        *   Efficiently manage the asset library.

4.  **Asset Versioning (if using version control):**

    *   **Description:** If the eli_lab Pipeline Hub integrates with a version control system (e.g., Git), the Asset Management system will integrate with it as well.
    *   **Usage:**

    *   **Benefits:**
        *   Tracks changes to assets over time.
        *   Allows you to revert to previous versions of assets.
        *   Protects against data loss.

5.  **Asset Export and Import:**

    *   **Description:** The eli_lab Pipeline Hub provides tools for exporting and importing assets to and from the asset library.
    *   **Usage:**
        1.  Select the object, choose the export options, and then click "Export".
        2.  Select a `.blend` file, import into the library, and use the linking tool to link.
    *   **Benefits:**
        *   Facilitates adding new assets to the library.
        *   Allows users to export assets for external use.

**Workflow Integration:**

The Asset Management feature is seamlessly integrated with other parts of the eli_lab Pipeline Hub. For example:

*   **Linked Libraries:** The asset library is the source of assets for linked libraries (see [Linked Libraries](elph_linkedlibraries)).
*   **Scene Setup:** Assets from the library can be automatically incorporated when using scene templates (see [Scene Setup](elph_scenesetup)).
*   **Data Export & Versioning:** Asset metadata and versioning are managed in conjunction with the data export and versioning tools (see [Data Export & Versioning](elph_dataexportversioning)).

**Best Practices:**

*   **Follow the Directory Structure:** Adhere to the established directory structure to ensure consistent organization.
*   **Use Descriptive Metadata:** Provide detailed and accurate metadata for all assets.
*   **Tag Assets Effectively:** Use relevant tags and keywords to improve searchability.
*   **Regularly Back Up the Asset Library:** Back up the asset library regularly to protect against data loss.
*   **Use Version Control:** If possible, integrate the asset library with a version control system to track changes and revisions.
*   **Keep the Library Clean:** Regularly review and remove outdated or unused assets.
*   **Use a proper Asset Naming Convention:** Consistent asset naming will keep the assets searchable and usable.
*   **Keep the assets simple:** A simple asset will be more robust to import, export, and update.

**Troubleshooting:**

*   **Asset Not Found in Search:** Check the spelling of keywords, ensure the asset is in the correct directory, etc.
*   **Metadata Missing:** Ensure metadata is correctly entered and saved.
*   **Versioning Issues:** 
*   **Assets in a different version of blender:** Make sure the assets are exported and imported in the same version of blender, and that the addon works.

For general issues, consult the [Troubleshooting](elph_troubleshooting) page.