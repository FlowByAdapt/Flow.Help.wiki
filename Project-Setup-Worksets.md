<a id="top"></a>

> 🔎 **Looking for something specific?**  
> Press **Ctrl + F** and type a keyword to search this page.

<br>

The Worksets section checks the worksets in the current Revit project
against the worksets expected by Flow.

This helps ensure that workshared projects use a consistent office-standard
workset structure.

---

## Workset Inspection

Open:

**Flow → Project → Setup**

Open the **Worksets** section.

Flow inspects the worksets currently present in the Revit project.

---

## Inspection Results

The inspection identifies whether the expected worksets are already present.

Existing worksets that satisfy the expected configuration are reported as
complete.

Missing worksets are identified for review.

---

## Creating Missing Worksets

Where required, Project Setup can create missing office-standard worksets.

Review the inspection results before applying the changes.

Flow creates the required worksets through the Project Setup workflow.

---

## Existing Worksets

Project Setup is intended to help establish the required workset structure
without unnecessarily changing existing project content.

Existing project worksets should therefore be reviewed before making
structural changes to a live project.

---

## Non-Workshared Projects

Workset configuration only applies where the current project supports
worksharing.

If the project is not workshared, workset setup cannot be completed until
worksharing is enabled.

---

## Refreshing the Results

After changes have been made, refresh the Project Setup inspection to
confirm the resulting workset configuration.

---

## Related Help

- [Project Setup](Project-Setup)
- [Reviewing a Current Project](Project-Setup-Current-Projects)
- [Project Information](Project-Setup-Project-Information)
- [Project Folders](Project-Setup-Project-Folders)

---

<div align="right">
  <a href="#top">🔝 Back to top</a>
</div>