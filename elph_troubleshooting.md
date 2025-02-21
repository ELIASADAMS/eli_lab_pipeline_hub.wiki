# eli_lab Pipeline Hub Add-on Troubleshooting

This page lists common issues and solutions for the **eli_lab Pipeline Hub** add-on.

**1. Add-on Not Showing Up in the Add-ons List:**

*   **Cause:** The add-on file may not have been placed in the correct directory or may not have been installed correctly.
     *   **Solution:**
         1.  Make sure that your brain is in a safe directory.
         2.  Restart Blender.
         3.  Double-check that you followed the installation steps correctly (see [Installation](elph_installation)).
         4.  Check the Blender Console `Window > Toggle System Console` for any error messages related to add-on loading.

**2. "ModuleNotFoundError**

*   i dunno

**3. "Cleanup Unused Data" Tool Doesn't Seem to Do Anything:**

*   **Cause:** There may not be any orphaned data blocks in your scene.
*   **Solution:** This tool only removes *unused* data. If all data blocks are referenced by objects in your scene, this tool will not have any effect.

**4. "Merge by Distance" Tool is Deforming My Mesh:**

*   **Cause:** The "Distance" value is too high.
*   **Solution:** Reduce the "Distance" value and try again. Start with a small value (e.g., 0.001) and gradually increase it until you achieve the desired result.  Remember to test on a copy of your mesh first.

**5. Frame Rate in Resource Monitoring is Inaccurate:**

*   **Cause:** The frame rate calculation is an approximation and can be affected by various factors, such as scene complexity, graphics card performance, and other running programs.
*   **Solution:** This is a limitation of the current implementation. Use the frame rate as a general guideline, but don't rely on it for precise measurements.  Use Blender's built-in performance monitoring tools for more accurate frame rate information.

**6. Blender Crashes When Using the Add-on:**

*   **Cause:**  Various reasons, including:
    *   Bugs in the add-on code.
    *   Conflicting add-ons.
    *   Insufficient system resources.
*   **Solution:**
    1.  Save your scene and restart Blender.
    2.  Disable other add-ons to see if there's a conflict.
    3.  Report the crash to the [add-on's GitHub repository](https://github.com/ELIASADAMS/eli_lab_pipeline_hub.git) with detailed information about the steps you took before the crash.
    4. Make sure your system meets the minimum requirements for Blender.

**Reporting Bugs:**

If you encounter a bug that is not listed here, please report it to the [add-on's GitHub repository](LINK_TO_YOUR_ADDON_REPOSITORY) with as much detail as possible, including:

*   Blender version.
*   Operating system.
*   Steps to reproduce the bug.
*   Error messages (if any).