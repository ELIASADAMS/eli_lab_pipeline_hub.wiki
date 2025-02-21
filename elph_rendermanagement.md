# Render Management

The Render Management feature in the eli_lab Pipeline Hub aims to streamline the rendering process, especially when using a render farm. It provides:

*   **Render Job Submission:** Tools for submitting render jobs to the render farm.
*   **Job Monitoring:** Tools for monitoring the progress of render jobs, including status, estimated completion time, and error reporting.
*   **Render Queue Management:** A system for managing the render queue, prioritizing jobs, and allocating resources.
*   **Dependency Management:** A system for defining dependencies between render jobs (e.g., compositing after rendering).
*   **Render Farm Integration:** Integration with the render farm's API to submit jobs, monitor progress, and retrieve results.
*   **Automated Frame Assembly:** Automatically assemble rendered frames into a final video or image sequence.
*   **Error Handling and Reporting:** A system to detect and report render errors, facilitating quick troubleshooting.

**Key Features and Functionality:**

1.  **Render Job Submission:**

    *   **Description:** Provides a user-friendly interface for submitting render jobs to the render farm. This includes specifying:
        *   The Blender scene file.
        *   The frame range to render.
        *   The render engine to use.
        *   The output directory.
        *   [Any other relevant render settings].

    *   **Benefits:** Simplifies the process of submitting render jobs and ensures that all required settings are specified correctly.

2.  **Job Monitoring:**

    *   **Description:** Provides tools for monitoring the progress of render jobs, including:
        *   Job status (e.g., Queued, Rendering, Completed, Failed).
        *   Estimated completion time.
        *   Render progress (e.g., percentage complete, current frame).
        *   Error messages.
        *   CPU and Memory usage.

    *   **Benefits:** Allows users to track the progress of their render jobs and identify any potential problems.

3.  **Render Queue Management:**

    *   **Description:** A system for managing the render queue, allowing users to:
        *   Prioritize jobs.
        *   Pause and resume jobs.
        *   Delete jobs.
        *   Allocate resources to specific jobs.

    *   **Benefits:** Optimizes render farm utilization and ensures that the most important jobs are completed first.

4.  **Dependency Management:**

    *   **Description:** Allows users to define dependencies between render jobs. For example:
        *   Compositing can only start after the rendering is complete.
        *   Multiple renders can be created before the final version.
        *   Specify an error on the render can be solved by rendering from scratch.

    *   **Benefits:** Automates complex workflows and ensures that tasks are completed in the correct order.

5.  **Automated Frame Assembly:**

    *   **Description:** Automatically assembles rendered frames into a final video or image sequence. This can include:
        *   Encoding the frames into a video file (`.mp4`).
        *   Creating an image sequence (`.png`, `.exr`).
        *   Applying color correction or other post-processing effects.

    *   **Benefits:** Automates the final stage of the rendering process and ensures that the output is in the correct format.

6.  **Error Handling and Reporting:**

    *   **Description:** Automatically detects and reports render errors. This can include:
        *   Missing textures.
        *   Memory errors.
        *   Rendering engine crashes.
    *   **Usage:** The errors will be reported. The user is recommended to check `troubleshooting` on the wiki to find the errors reported.
    *   **Benefits:** Allows users to quickly identify and resolve render errors, reducing wasted render time.

**Workflow:**

1.  Prepare your scene for rendering.
2.  Submit a render job using the render job submission tool.
3.  Monitor the progress of the job using the job monitoring interface.
4.  Manage the render queue as needed to optimize render farm utilization.
5.  Define any necessary dependencies between render jobs.
6.  After the job is complete, retrieve the rendered frames.
7.  Automatically assemble the frames into a final video or image sequence.
8.  Troubleshoot any render errors that are reported.

**Best Practices:**

*   Optimize your scenes for rendering to minimize render times.
*   Test your render settings locally before submitting jobs to the render farm.
*   Use the job monitoring interface to track the progress of your jobs.
*   Prioritize your jobs based on their importance.
*   Define dependencies between jobs to automate complex workflows.
*   Back up your rendered frames regularly.
*   Ensure all textures and linked assets are available for the server.
*   Keep everything updated for the latest version.

**Troubleshooting:**

*   **Long render times:** Optimize your render settings.
*   **Missing textures:** Ensure the file paths are linked properly.
*   **Incorrect output:** Chose the right config when configuring all the objects.
*   **Corrupt results**: Make sure all the settings are compatible.

For general issues, consult the [Troubleshooting](elph_troubleshooting) page.