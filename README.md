# Terraform Dependency Map

> Note: This project is vibe coded.

This project is a single-page visual map for multi-cloud Terraform resource dependencies.

It currently includes four interactive maps:
- Azure - AKS Cluster (`azure_aks`)
- Azure - Virtual Machine (`azure_vm`)
- AWS - EC2 Instance (`aws_ec2`)
- AWS - VPC (`aws_vpc`, minimal core setup)

## What is in the HTML

The app is implemented in [`terraform-dependency-map.html`](/Users/shashankramakanth/Documents/GitHub/terraform-dependency-map/terraform-dependency-map.html) using React (via CDN) and Babel in the browser.

Key parts:
- `resourceConfigs`: provider-qualified map definitions (`azure_aks`, `azure_vm`, `aws_ec2`, `aws_vpc`) with resources, dependency edges, legend groups, and Terraform creation order.
- `aws_vpc` now focuses on only core resources for a basic public VPC foundation (VPC, IGW, subnet, route table, route, association).
- Layered UI: shows resources in ordered sections (foundation, networking, identity/auth, compute, etc.).
- Detail panel: click a resource card to view what it is, why it is needed, and its dependencies.
- Dependency highlighting: hover dependency tags to highlight related resources.
- Segregated selectors:
  - Cloud Provider dropdown (Azure or AWS)
  - Resource Map dropdown filtered by the selected provider
- Theme toggle: dark/light mode with CSS variables.
- Auto-created resources section: lists resources managed by Azure/AWS that are not directly created in Terraform.

Styles are in [`terraform-dependency-map-diagram.css`](/Users/shashankramakanth/Documents/GitHub/terraform-dependency-map/terraform-dependency-map-diagram.css).

## Run locally

No build step is required.

1. Open [`terraform-dependency-map.html`](/Users/shashankramakanth/Documents/GitHub/terraform-dependency-map/terraform-dependency-map.html) in a browser.
2. Make sure you have internet access (React and Babel are loaded from CDN).
3. Use `Cloud Provider` to choose Azure or AWS.
4. Use `Resource Map` to choose the dependency map available for that provider.
