<a id="top"></a>

> 🔎 **Looking for something specific?**  
> Press **Ctrl + F** and type a keyword to search this page.

<br>

Use this page to resolve common issues encountered while using **Project Setup**.

Project Setup performs a number of checks against the current Revit project,
project configuration and external project locations. Some options may therefore
be unavailable until the required project information or conditions are present.

---

## Project Setup Will Not Open

If Project Setup does not open from the Flow ribbon:

1. Confirm that the **Flow** ribbon has loaded correctly.
2. Check whether other Flow tools open normally.
3. Close and restart Revit.
4. Try opening Project Setup again.

If other Flow tools are also unavailable, the issue may relate to the Flow
installation rather than Project Setup itself.

---

## Create Project Is Disabled

The **Create Project** button remains unavailable until Project Setup has enough
information to create a valid project.

Check that:

- a valid **Project Profile** has been selected;
- the required project information has been entered;
- the selected profile is available for the current Revit version; and
- the required Revit template is available.

If a required selection is missing, complete that selection before continuing.

See:

➡️ **[Creating a New Project](Project-Setup-New-Projects)**

---

## Project Profile Is Not Available

Project profiles are filtered according to the current Revit version and the
configuration available to Project Setup.

If the expected profile does not appear:

1. Confirm that you are using the intended version of Revit.
2. Check the available profiles in the Project Setup window.
3. Confirm that the required office template is available for that Revit version.

If the profile should be available but is still missing, report the issue to
the Flow administrator.

---

## Project Template Is Not Available

Flow uses the selected Project Profile to determine the appropriate
office-approved Revit template.

If the required template cannot be found, project creation may not be available.

Check that:

- the correct Project Profile has been selected;
- the appropriate template exists for the current Revit version; and
- the office Revit library is accessible.

Do not substitute an unrelated template simply to continue the setup process.

---

## Project Information Is Incomplete

Project Setup checks the required project information before applying changes
or using that information elsewhere in the setup workflow.

If information is reported as incomplete:

1. Open the **Project Information** section.
2. Review the current and proposed values.
3. Complete any required information.
4. Apply the changes.
5. Refresh the Project Setup inspection.

See:

➡️ **[Project Information](Project-Setup-Project-Information)**

---

## A Project Information Field Cannot Be Changed

Some project information fields may be unavailable for editing.

Project Setup may identify a field where:

- the required parameter does not exist;
- the parameter is read-only; or
- the parameter cannot currently be modified.

If a required parameter is missing from the project, report the issue rather
than creating a replacement parameter manually.

This helps ensure that project parameters remain consistent with the
office-standard configuration.

---

## Worksets Are Reported as Missing

Project Setup compares the current project worksets with the expected Flow
configuration.

If required worksets are missing, review the inspection results before creating
them.

See:

➡️ **[Worksets](Project-Setup-Worksets)**

---

## Worksets Cannot Be Created

Worksets are only available in a workshared Revit project.

If the project is not currently workshared, Project Setup cannot complete the
workset configuration.

Confirm the project's worksharing status before continuing.

---

## Project Folders Are Reported as Missing

Project Setup checks configured project storage locations independently.

A folder may be reported as missing because:

- the project folder has not yet been created;
- the selected storage location is unavailable;
- the project information required for folder naming is incomplete; or
- the computer cannot currently access the configured location.

Review the folder target before creating any folders.

See:

➡️ **[Project Folders](Project-Setup-Project-Folders)**

---

## A Project Folder Location Is Unavailable

If a configured project location cannot be accessed, first confirm that the
location is available outside Revit.

For example, check that:

- the required network or project storage location is accessible;
- you have access to the location; and
- the location has not been disconnected or moved.

Project Setup cannot create folders in a location that is unavailable to the
current workstation.

---

## I Do Not Want to Create Folders in Every Location

Project folder targets can be selected individually.

Use the checkboxes in the Project Folders section to select only the locations
that should be processed.

Unselected locations will not be provisioned.

---

## Project Setup Is Showing Old Information

Project Setup does not continuously re-inspect the project while you work.

If the Revit project or external project folders have changed since the last
inspection, use **Refresh** to run the inspection again.

This is particularly useful after:

- updating Project Information;
- creating worksets;
- creating project folders; or
- making relevant changes outside Project Setup.

---

## The Status Still Shows Incomplete After Making Changes

Run **Refresh** after completing the required setup action.

Project Setup will inspect the current state again and update the displayed
status.

If the item continues to show as incomplete, review the relevant setup section
to determine which requirement has not been satisfied.

---

## Something Does Not Look Right

If Project Setup reports unexpected information:

1. Do not repeatedly apply the same setup action.
2. Refresh the inspection.
3. Review the affected setup section.
4. Confirm the current state directly in Revit or the relevant project location.

If the result still appears incorrect, report the issue to the Flow administrator.

Where possible, include:

- the Revit version;
- the project number or project name;
- the Project Setup section affected;
- what you expected to happen;
- what actually happened; and
- a screenshot of the Project Setup window.

---

## Related Help

- [Project Setup](Project-Setup)
- [Creating a New Project](Project-Setup-New-Projects)
- [Reviewing a Current Project](Project-Setup-Current-Projects)
- [Project Information](Project-Setup-Project-Information)
- [Worksets](Project-Setup-Worksets)
- [Project Folders](Project-Setup-Project-Folders)

---

<div align="right">
  <a href="#top">🔝 Back to top</a>
</div>