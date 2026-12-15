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
<li>Architected and built a multi-tenant SaaS platform (<strong>Sadeem</strong>) for surveying-grade <strong>3D point cloud</strong> analysis, leading a 3-engineer team.</li>
<li>Engineered the <strong>WebGL</strong> 3D engine: forked Potree into a headless <strong>TypeScript</strong> package on <strong>three.js</strong>, with 20+ interactive tools including polygon cut, transform gizmo, <strong>ICP</strong> alignment, cloud-to-mesh and cloud-to-cloud comparison, leveling, and measurement.</li>
<li>Cut processing time on 26M+ point clouds by porting operations to <strong>CUDA</strong> (<strong>CuPy</strong> RawKernels), shipping a patched <strong>GPU</strong> octree builder, and replacing <strong>laspy</strong> with a purpose-built raw <strong>LAS</strong> reader/writer.</li>
<li>Built the <strong>drone photogrammetry</strong> pipeline, driving <strong>RealityScan</strong> over REST with checkpoint/resume across multi-hour reconstructions of 200GB captures, plus a <strong>GLB</strong> to <strong>OGC 3D Tiles</strong> tiler and a from-scratch tile streamer for browser mesh streaming.</li>
<li>Designed the full-stack architecture using <strong>FastAPI</strong>, <strong>SQLModel</strong>, <strong>PostgreSQL</strong>, <strong>React</strong>, <strong>TypeScript</strong>, and <strong>Bun</strong>, with <strong>MinIO</strong> S3 storage, <strong>tusd</strong> resumable uploads, snapshot-based undo/redo versioning, and a per-project job scheduler with crash recovery.</li>
<li>Built surveying and CAD workflows including <strong>RTK</strong> geodetic coordinate transforms (<strong>pyproj</strong>), <strong>AutoCAD DXF</strong> import/export, 2D-to-3D floorplan comparison, excavation volume estimation, wall deviation analysis, and automated <strong>PDF</strong> survey reports.</li>
</ul>
{{< /timelineItem >}}

{{< timelineItem icon="caredoct.jpg" header="Full Stack Software Engineer" badge="2025/03 - 2026/03" subheader="CareDoct - Kuala Lumpur, Malaysia" >}}
<ul>
<li>Participated in high-level technical planning, product architecture, infrastructure design, and problem-solving with the engineering team.</li>
<li>Rearchitected existing applications to improve performance, reliability, and scalability.</li>
<li>Developed <strong>AI-based</strong> medical industry applications using <strong>React</strong>, <strong>FastAPI</strong>, and <strong>MongoDB</strong>.</li>
<li>Resolved critical cloud deployment issues and improved overall infrastructure.</li>
<li>Led <strong>refactoring</strong> of the <strong>entire codebase</strong> of the company's main product.</li>
</ul>
{{< /timelineItem >}}

{{< timelineItem icon="ebtech.jpg" header="Software Engineer (Contractor)" badge="2024/08 - 2026/04" subheader="EB-Tech - Kuala Lumpur, Malaysia" color="white" >}}
<ul>
<li>Co-developed a multi-tenant enterprise <strong>carbon emissions tracking</strong> platform covering Scope 3 compliance reporting, RBAC, and audit logging, using <strong>React</strong>, <strong>FastAPI</strong>, and <strong>PostgreSQL</strong>.</li>
<li>Developed an <strong>environmental impact verification</strong> system with 7 role-specific portals built as a <strong>Bun</strong> monorepo, with a <strong>FastAPI</strong> backend.</li>
<li>Built features for a multi-tenant <strong>reforestation impact tracking</strong> platform with <strong>PostGIS</strong> geospatial tree data, NFT digital asset integration, and 4 role-specific <strong>React</strong> frontends.</li>
<li>Implemented features for a <strong>Next.js</strong> rice farming management system with IoT sensor monitoring, geospatial mapping, and real-time analytics dashboards.</li>
</ul>
{{< /timelineItem >}}

{{< timelineItem icon="ipserverone.jpeg" header="Network & DevOps Engineer (Intern)" badge="2024/07 - 2024/12" subheader="IP ServerOne - Selangor, Malaysia" >}}
<ul>
<li>Developed a fully automated and streamlined <strong>VXLAN</strong> management system using <strong>Ansible</strong>, <strong>AWX</strong>, and <strong>NetBox</strong> for data center networking.</li>
<li>Automated network management and deployment tasks using <strong>Python</strong>.</li>
<li>Built network monitoring dashboards using <strong>Grafana</strong>, <strong>Telegraf</strong>, and <strong>InfluxDB</strong>.</li>
<li>Configured and deployed <strong>RPKI</strong> for border routers.</li>
<li>Migrated <strong>Cisco</strong> routers to <strong>Juniper</strong> replacement routers, and managed Cisco and Juniper routers and switches.</li>
<li>Developed scripts and pipelines for an <strong>OpenStack</strong>-based cloud platform using <strong>Bash</strong>, <strong>Ansible</strong>, <strong>Terraform</strong>, and <strong>Packer</strong>.</li>
</ul>
{{< /timelineItem >}}

{{< timelineItem icon="um.jpeg" header="Teaching Assistant" badge="2024/03 - 2024/06" subheader="Universiti Malaya - Kuala Lumpur, Malaysia" >}}
<ul>
<li>Assisted in the <strong>Network Technology Foundation</strong> course, supporting lecturers, teaching undergraduate students, and leading hands-on lab sessions.</li>
</ul>
{{< /timelineItem >}}

{{< timelineItem icon="fend.jpeg" header="Full Stack Developer" badge="2022/11 - 2023/05" subheader="Fend Tech Sdn. Bhd. - Kuala Lumpur, Malaysia" >}}
<ul>
<li>Developed a real-time <strong>computer vision</strong> monitoring dashboard using <strong>React</strong> and <strong>Supabase</strong>, integrating live camera feeds.</li>
<li>Trained and evaluated <strong>YOLOv8</strong>-based models, including dataset collection, labeling, and model fine-tuning.</li>
<li>Managed cloud migration from <strong>Azure</strong> to <strong>AWS</strong>, and configured infrastructure and <strong>CI/CD</strong> pipelines using <strong>AWS CDK</strong>.</li>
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
