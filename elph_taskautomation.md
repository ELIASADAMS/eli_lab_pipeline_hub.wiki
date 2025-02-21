# Task Automation

The Task Automation feature in the eli_lab Pipeline Hub provides a set of tools and techniques for automating repetitive tasks in Blender. This includes:

*   **Scripting Support:** Provides a framework for running custom Python scripts within Blender.
*   **Macro Recording:** Allows users to record sequences of actions and replay them automatically.
*   **Batch Processing:** Enables users to perform tasks on multiple files or objects at once.
*   **Event Triggers:** Allows tasks to be triggered by specific events, such as file save, render completion, or user interaction.
*   **Custom Tools:** Pre-built tools for automating common tasks.
*   **Command-Line Operation:** Option to run certain commands on the Command Line to reduce PC usage and improve speeds.

**Key Features and Functionality:**

1.  **Scripting Support:**

    *   **Description:** Provides a framework for running custom Python scripts within Blender. This includes:
        *   A built-in script editor.
        *   Access to the Blender Python API (bpy).
        *   Tools for managing and executing scripts.
        *   Code snippets to easily create small automations.
    *   **Usage:** Open the Script Editor in Blender. Write your script, save it, and run it. Make sure to follow the Blender Python API documentation to automate tasks.
    *   **Benefits:** Enables users to automate a wide range of tasks, from simple object manipulation to complex scene generation.

2.  **Macro Recording:**

    *   **Description:** Allows users to record sequences of actions and replay them automatically. This is useful for automating repetitive tasks that don't require complex logic.
    *   **Usage:** Start recording a macro through `eli_lab Pipeline Hub Menu > Automation > Start Macro Recording`. Perform your tasks, stop the Macro and save it for later use.
    *   **Benefits:** Simplifies the automation of repetitive tasks that don't require scripting.

3.  **Batch Processing:**

    *   **Description:** Enables users to perform tasks on multiple files or objects at once. This is useful for tasks such as:
        *   Converting multiple files to a different format.
        *   Applying the same modifier to multiple objects.
        *   Rendering multiple scenes in a sequence.
    *   **Usage:** Access the Batch Processing tool through `eli_lab Pipeline Hub Menu > Automation > Batch Process`. Add all of the items and select the process for all of them.
    *   **Benefits:** Saves time and effort when performing tasks on multiple files or objects.

4.  **Event Triggers:**

    *   **Description:** Allows tasks to be triggered by specific events:
        *   File save
        *   Render Completion
        *   Object Selected
        *   Frame Changed
    *   **Benefits:** Automates tasks based on user actions, creating a smoother workflow.

5.  **Custom Tools:**

    *   **Description:** The eli_lab Pipeline Hub includes a set of pre-built tools for automating common tasks.
    *   **Benefits:** Automates common tasks without the need for scripting or macro recording.

6.  **Command-Line Operation:**

    *   **Description:** Some commands can be performed on the Command Line. This can reduce the PC use.
    *   *   **List the Commands that can be automated, and what is their purpose.** For example: Automated FBX export.
    *   **Usage:** The Command Line can be used by writing `code`.
    *   **Benefits:** Reduced PC usage, and potential speed increases.

**Workflow:**

1.  Identify repetitive tasks in your workflow that can be automated.
2.  Choose the appropriate automation method (scripting, macro recording, batch processing, event triggers, or custom tools).
3.  Create or configure the automation tool.
4.  Test the automation to ensure that it works correctly.
5.  Integrate the automation into your workflow.
6.  Repeat for all of the processes.

**Best Practices:**

*   Start with simple automations and gradually increase complexity.
*   Use descriptive names for your scripts and macros.
*   Comment your code to make it easier to understand and maintain.
*   Test your automations thoroughly before integrating them into your workflow.
*   Share your automations with other members of the team.
*   Make them scalable for multiple cases.
*   Reduce PC usage as much as possible.

**Troubleshooting:**

*   **Script Errors:** Check your code for syntax errors.
*   **Macro Recording Issues:** Ensure you have enabled Macro Recording before performing the tasks.
*   **Batch Processing Errors:** Verify that all files are of the correct format.
*   **Event Triggers Not Firing:** Ensure the correct event is firing and the task is configured correctly.
*   **Problems while using the Command Line:** Check admin permissions, and command variables.

For general issues, consult the [Troubleshooting](elph_troubleshooting) page.