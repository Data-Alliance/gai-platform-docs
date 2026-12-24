# **Workload Templates**

Create workloads quickly from pre-configured templates, or register settings you use often as a template.

!!! tip
    A template includes the container image, port, other options, and a usage guide (README).<br>
    When you select a template, the settings in the workload creation steps are filled in automatically.

---

## **Browse Templates**

1. In the Deploy Mode left menu, click **Deploy Workloads > Workload Templates**.
![001_workload-templates](img_en/workload-templates/001_workload-templates.png)
1. Find the template you want with the tabs, category, sort order, and search.

| **Item** | **Description** |
| --- | --- |
| All / Featured Templates / My Templates | All templates, templates recommended by gcube, and templates you registered |
| ♡ (Like) | Show only templates you liked |
| Category | LLMA, Data Science, General Deep Learning, Video Generation, 3D & Graphics, Bioinformatics, Scientific Computing, Computer Vision, Audio / Speech |
| Sort | Latest / Most Liked / Most Deployed |
| Search templates | Search by template name |

**Template card information**: Sub-category, template name, description, tags, container image, number of likes, number of deployments, registration date

---

## **View Template Details and Deploy**

1. Click a template card to open the details pop-up.
![002_workload-templates](img_en/workload-templates/002_workload-templates.png)
1. Check the template information, workload settings, and README.
1. Click the **Deploy Workload** button to start creating a workload from this template.

| **Item** | **Description** |
| --- | --- |
| Template Info | Description, Category, Tags, Registered, Last Modified, Registrant |
| Workload Settings | Container Image, Port, Volume |
| README | Included environment, how to use it, environment variables, and more |

!!! note
    Environment variables described in the README (e.g., automatic Git repository clone, JupyterLab authentication) take effect when you enter them in **Container Environment Variables** in Step 2 of workload creation.

---

## **Use a Template When Creating a Workload**

1. In Step 1 of **Create Workload**, turn on **Use Template**.
![003_workload-templates](img_en/workload-templates/003_workload-templates.png)
1. Click a template card to select it. Use **View Details** to see the details.
1. When you go to the **Next Step**, the registry type, container image, port, and other settings are filled in with the template values. The workload description is also filled in from the template description, and you can edit it.
![004_workload-templates](img_en/workload-templates/004_workload-templates.png)
1. Verify the image, then complete the remaining steps (GPU Settings → Other Options → Final Deployment).

---

## **Register a Template**

1. Click the **+ Register Template** button at the top right of the **Workload Templates** screen.
1. Enter the **Template Workload Settings** and **Additional Options**.
![005_workload-templates](img_en/workload-templates/005_workload-templates.png)
1. Enter the template details and click the **Register Template** button.
![006_workload-templates](img_en/workload-templates/006_workload-templates.png)

| **Section** | **Item** | **Description** |
| --- | --- | --- |
| Template Workload Settings | Registry, Container Image, Port (required) | Add containers with **+** next to the container tab for a multi-container setup |
| | Initial Container Command (optional) | Enter a command to override the image's default CMD |
| | Environment Variables (optional) | Environment variables injected when the container runs |
| Additional Options | Use Istio Proxy, Minimum CUDA Version, Shared Memory | Same as Step 4 of workload creation |
| Template details | Template name (required) | Up to 60 characters; shown to other users |
| | Description (required) | Up to 300 characters. Shown in the list and on the detail screen |
| | Markdown Guide (Readme) (optional) | Write / Preview tabs |
| | Category (required) | Selecting a top-level category shows its sub-categories. Multiple selections allowed |
| | Tags (optional) | Press Enter to add a tag (up to 10) |

!!! warning
    Registered templates may be shown to other users. Do not put sensitive information (tokens, passwords) in the image or README.<br>
    Templates you register appear on the **My Templates** tab.

---

<div style="text-align: center;" markdown>
[Next: Deploy a Workload →](deploy-workload.en.md){ .md-button .md-button--primary }
</div>
