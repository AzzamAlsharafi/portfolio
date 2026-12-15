---
title: "Resume"
date: 2024-12-20T11:49:00+08:00
draft: false

showDate: false
showHeadingAnchors: false
showReadingTime: false
showWordCount: false
sharingLinks: false
showEdit: false
layoutBackgroundHeaderSpace: false
heroStyle: background
showPagination: false
menu: main
---

Download <a href="/resume.pdf" target="_blank">PDF resume</a>.

## Experience

{{< timeline >}}

{{< timelineItem icon="leafloat.svg" header="Software Engineer" badge="2026/04 - present" subheader="Leafloat Robotics - Kuala Lumpur, Malaysia" color="white" >}}
<ul>
<li>Led a 3-engineer team to architect and build a multi-tenant <strong>3D point cloud</strong> SaaS platform using <strong>FastAPI</strong>, <strong>PostgreSQL</strong>, <strong>React</strong>, <strong>TypeScript</strong>, <strong>MinIO</strong> S3, and <strong>tusd</strong> resumable uploads.</li>
<li>Engineered a headless <strong>TypeScript</strong>/<strong>WebGL</strong> 3D engine (forked Potree on <strong>three.js</strong> with <strong>Google 3D Tiles</strong>) with 20+ CAD/surveying tools: polygon cut, <strong>ICP</strong> alignment, <strong>RTK</strong> transforms, <strong>AutoCAD DXF</strong> compare, wall deviation, excavation, and <strong>PDF</strong> reports.</li>
<li>Cut 240-region mask queries on 20M+ point clouds from <strong>5.5 s to 0.47 s</strong> (11&times; faster, 20M points in <strong>0.6 s</strong> on RTX 4060) using <strong>CUDA</strong> (<strong>CuPy</strong>) kernels, a patched <strong>GPU</strong> octree builder, and a zero-copy raw <strong>LAS</strong> reader/writer.</li>
<li>Built a <strong>drone photogrammetry</strong> pipeline driving <strong>RealityScan</strong> over REST with checkpoint/resume for <strong>200 GB</strong> captures, plus a <strong>GLB</strong>-to-<strong>OGC 3D Tiles</strong> tiler and browser tile streamer.</li>
<li>Configured multi-stage <strong>Docker</strong> builds (<strong>PotreeConverter</strong>, <strong>CloudCompare</strong>), <strong>CI</strong> pipelines, and <strong>Traefik</strong> / <strong>Dokploy</strong> deployments.</li>
</ul>
{{< /timelineItem >}}

{{< timelineItem icon="caredoct.jpg" header="Full Stack Software Engineer" badge="2025/03 - 2026/03" subheader="CareDoct - Kuala Lumpur, Malaysia" >}}
<ul>
<li>Built an <strong>AI clinical dictation</strong> platform (<strong>React</strong>, <strong>FastAPI</strong>, <strong>MongoDB</strong>) for doctor, nurse, and admin workflows, transcribing visits up to surgeries into summaries and auto-filled medical/insurance forms.</li>
<li>Automated claim submission and status syncing across multiple insurance portals using <strong>Playwright</strong> RPA pipelines.</li>
<li>Built an <strong>AI medical document reader</strong> allowing hospitals to upload large libraries (including scanned handwritten notes) and search them via AI chat.</li>
<li>Resolved a cascading <strong>AWS ECS</strong> and load balancer health-check failure loop causing repeated backend container restarts.</li>
<li>Led a full codebase refactor of the core product to improve reliability and maintainability.</li>
</ul>
{{< /timelineItem >}}

{{< timelineItem icon="ebtech.jpg" header="Software Engineer (Contractor)" badge="2024/08 - 2026/04" subheader="EB-Tech - Kuala Lumpur, Malaysia" color="white" >}}
<ul>
<li>Co-developed a multi-tenant <strong>carbon emissions tracking</strong> platform with Scope 3 compliance reporting, RBAC, and audit logging (<strong>React</strong>, <strong>FastAPI</strong>, <strong>PostgreSQL</strong>).</li>
<li>Built an <strong>environmental impact verification</strong> system with 7 role-specific portals in a <strong>Bun</strong> monorepo and <strong>FastAPI</strong> backend.</li>
<li>Built features for a multi-tenant <strong>reforestation tracking</strong> platform with <strong>PostGIS</strong> geospatial data, NFT integration, and 4 <strong>React</strong> portals.</li>
<li>Implemented IoT sensor monitoring, geospatial mapping, and real-time analytics for a <strong>Next.js</strong> rice farming platform.</li>
</ul>
{{< /timelineItem >}}

{{< timelineItem icon="ipserverone.jpeg" header="Network & DevOps Engineer (Intern)" badge="2024/07 - 2024/12" subheader="IP ServerOne - Selangor, Malaysia" >}}
<ul>
<li>Built an automated <strong>VXLAN</strong> management system using <strong>Ansible</strong>, <strong>AWX</strong>, and <strong>NetBox</strong> for data center networking.</li>
<li>Automated network operations with <strong>Python</strong> and built monitoring dashboards in <strong>Grafana</strong>, <strong>Telegraf</strong>, and <strong>InfluxDB</strong>.</li>
<li>Configured and deployed <strong>RPKI</strong> for border routers; migrated <strong>Cisco</strong> routers to <strong>Juniper</strong> replacements and maintained both.</li>
<li>Developed provisioning pipelines for an <strong>OpenStack</strong> cloud platform using <strong>Bash</strong>, <strong>Ansible</strong>, <strong>Terraform</strong>, and <strong>Packer</strong>.</li>
</ul>
{{< /timelineItem >}}

{{< timelineItem icon="um.jpeg" header="Teaching Assistant" badge="2024/03 - 2024/06" subheader="Universiti Malaya - Kuala Lumpur, Malaysia" >}}
<ul>
<li>Led hands-on <strong>Cisco CCNAv7</strong> labs for <strong>Network Technology Foundation</strong>, covering IPv4/IPv6 subnetting, switching, VLANs, routing, and packet analysis.</li>
</ul>
{{< /timelineItem >}}

{{< timelineItem icon="fend.jpeg" header="Full Stack Developer" badge="2022/11 - 2023/05" subheader="Fend Tech Sdn. Bhd. - Kuala Lumpur, Malaysia" >}}
<ul>
<li>Built a real-time <strong>computer vision</strong> monitoring dashboard with live camera feeds (<strong>React</strong>, <strong>Supabase</strong>).</li>
<li>Collected, labeled, and fine-tuned <strong>YOLOv8</strong> object detection models.</li>
<li>Migrated cloud workloads from <strong>Azure</strong> to <strong>AWS</strong> and configured <strong>CI/CD</strong> pipelines using <strong>AWS CDK</strong>.</li>
</ul>
{{< /timelineItem >}}

{{< /timeline >}}

---

## Certificates

{{< timeline >}}

{{< timelineItem icon="ccna.png" header="Cisco Certified Network Associate (CCNA)" badge="2024/03" color="white" >}}
<a href="/ccna.pdf" target="_blank">Certificate</a>
{{< /timelineItem >}}

{{< /timeline >}}

---

## Education

{{< timeline >}}

{{< timelineItem icon="ukm.png" header="Universiti Kebangsaan Malaysia (UKM)" badge="2025/10 - present" subheader="Master of Computer Science" color="white" >}}
Thesis: <em>Attack-Type-Aware Deep Reinforcement Learning for DDoS Mitigation in Software-Defined Networks</em> (In Progress).
{{< /timelineItem >}}

{{< timelineItem icon="um.jpeg" header="Universiti Malaya (UM)" badge="2021/10 - 2025/02" subheader="Bachelor of Computer Science (Computer System & Network)" >}}
CGPA: 3.88 / 4.0, Pass With Honours (With Distinction).
{{< /timelineItem >}}

{{< /timeline >}}
