

共享


您说：
写一段数据收集过程的说明，大致概括一下你们从各个渠道收集有关office building大楼温室气体排放的相关数据并整合等等

1/3

ChatGPT 说：
ChatGPT
数据收集过程说明
我们从多个渠道收集了与办公楼温室气体排放相关的数据，并对这些数据进行了整合与标准化。具体包括以下步骤：

公开数据库与政府报告
我们从国际和本地的政府机构、能源监管机构及环境组织的公开数据库中获取了建筑排放因子、能源使用数据以及相关标准。这些数据来源权威性高，例如国际能源署（IEA）和本地环境局（NEA）。

学术研究与行业报告
我们参考了最新的学术研究和行业白皮书，以补充具体排放因子的缺失值，特别是与办公楼运营相关的范围3排放（如废物处理、员工差旅排放等）。

企业自报数据
从实际办公楼运营方收集了自报的能耗数据，包括电力、水、天然气等具体使用量，并结合这些数据计算直接和间接排放。

第三方监测平台
为确保数据覆盖广泛且最新，我们还采集了第三方碳排放监测平台提供的数据，主要涉及跨不同地区和建筑类型的排放数据，作为对比和补充。

数据整合与标准化
收集到的多来源数据经过单位转换、重复值清理及缺失值处理，统一为可比的指标格式（如 kg CO₂e）。随后，我们根据办公楼的功能面积、能源使用强度等维度重新整合，确保数据适用于温室气体排放建模和分析。

通过以上多层次的数据收集和整合，我们为办公楼温室气体排放研究提供了全面且可靠的数据基础。






您说：
转换成英文
ChatGPT 说：
ChatGPT
Data Collection Process
We collected data on greenhouse gas emissions from office buildings through multiple channels and integrated it into a standardized format. The process is outlined below:

Public Databases and Government Reports
Data was sourced from publicly available databases provided by international and local government agencies, energy regulators, and environmental organizations. These authoritative sources include institutions like the International Energy Agency (IEA) and local environmental agencies (e.g., NEA).

Academic Studies and Industry Reports
To supplement missing emission factors, especially for Scope 3 emissions related to office building operations (e.g., waste management, business travel), we referred to recent academic studies and industry white papers.

Self-Reported Data from Enterprises
We gathered self-reported operational data from office building operators, including detailed energy usage for electricity, water, and natural gas. These were used to calculate both direct and indirect emissions.

Third-Party Monitoring Platforms
To ensure broader and more up-to-date coverage, we utilized data from third-party carbon emission monitoring platforms, focusing on emissions data across different regions and building types for comparison and enrichment.

Data Integration and Standardization
The collected data underwent unit conversion, duplicate cleaning, and missing value handling to ensure consistency. All data were unified into comparable metrics (e.g., kg CO₂e). We then restructured the data based on metrics like functional floor area and energy use intensity, ensuring its suitability for greenhouse gas emissions modeling and analysis.

By following this multi-faceted data collection and integration process, we established a comprehensive and reliable dataset to support the analysis of greenhouse gas emissions from office buildings.






您说：
github上的wiki是什么结构呀？怎么制作成好看的结构
ChatGPT 说：
ChatGPT
GitHub Wiki 是一个文档管理工具，可以帮助你为项目编写和组织文档。它的结构类似于一个小型的网站，通常包括多个页面，页面之间可以通过链接进行导航。以下是 GitHub Wiki 的基本结构及一些建议，帮助你创建一个好看且易于导航的 Wiki：

GitHub Wiki 基本结构
主页 (Home)

每个 Wiki 都有一个默认的主页（Home.md）。这是用户访问 Wiki 时看到的第一个页面，通常包含项目的简介、主要功能和导航链接。
页面结构

每个页面都是一个 Markdown 文件（.md），可以包含文本、代码块、图片、表格、链接等内容。
页面之间可以通过链接连接，比如 [Page Title](Page-Title)。
导航目录 (Sidebar)

你可以为 Wiki 添加一个侧边栏文件（_Sidebar.md）。侧边栏通常包含项目主要页面的链接，方便快速导航。
目录页 (Table of Contents)

你可以手动创建一个目录页面，列出所有文档的结构层级。
页面布局和样式

虽然 GitHub Wiki 没有自定义样式的功能，但 Markdown 本身支持多种排版方式，可以通过合理设计提高可读性。
制作好看的 GitHub Wiki 的技巧
清晰的层级结构

确保文档有逻辑清晰的层级结构，主页可以列出主要部分：
scss
复制代码
## Table of Contents
- [Introduction](Home)
- [Installation Guide](Installation-Guide)
- [User Manual](User-Manual)
- [API Documentation](API-Documentation)
- [FAQ](FAQ)
使用 _Sidebar.md 创建导航栏

将侧边栏文件 _Sidebar.md 上传到 Wiki 的根目录中。例如：
scss
复制代码
## Navigation
- [Home](Home)
- [Installation](Installation-Guide)
- [Features](Features)
- [API Documentation](API-Documentation)
- [Contribution Guide](Contribution-Guide)
为页面添加标题和子标题

使用 Markdown 标题来分隔内容：
markdown
复制代码
# Main Title
## Subsection 1
### Subsection 1.1
插入图片和图表

使用 Markdown 或 HTML 插入图片：
markdown
复制代码
![Image Description](URL_or_Path)
或用图表工具（如 mermaid.js），通过代码块生成流程图：
markdown
复制代码
```mermaid
graph TD;
    A[Start] --> B[Process];
    B --> C[End];
链接页面

使用相对路径链接其他 Wiki 页面：
markdown
复制代码
[Installation Guide](Installation-Guide)
表格排版

使用 Markdown 创建简单的表格：
markdown
复制代码
| Feature      | Description           |
|--------------|-----------------------|
| Fast         | High performance      |
| Flexible     | Easy to customize    |
使用模板

定义一些通用的文档模板，例如“问题报告模板”、“贡献指南模板”，提高文档一致性。
美化代码块

使用 Markdown 代码块高亮代码（支持多种语言）：
markdown
复制代码
```python
def hello_world():
    print("Hello, World!")
复制代码
FAQ 和术语表

添加 FAQ 页面和术语表，方便用户快速解决问题或了解专业术语。
版本控制与更新

定期更新 Wiki 内容，并记录更新日志（Changelog），让用户了解文档的改动。
如何制作
创建 Wiki

在 GitHub 仓库页面，点击 Wiki 标签，选择 Create the first page，开始创建内容。
编写 Markdown 文档

使用 Markdown 编辑页面内容，灵活使用标题、列表、链接和图片等。
上传辅助文件

如果需要图片或附件，可以将这些文件上传到项目的代码仓库，引用其 URL。
测试链接

在发布之前，检查所有链接和图片是否可以正确显示。
优化排版

保持文字精炼，分段清晰，避免过长的内容堆叠在一个页面。
通过合理的结构设计和美观的排版，可以让你的 GitHub Wiki 不仅内容清晰，还能更具吸引力和实用性！






您说：
主页怎么做
ChatGPT 说：
ChatGPT
如何制作一个好看的 GitHub Wiki 主页
GitHub Wiki 的主页（Home.md）是用户访问 Wiki 时看到的第一个页面，因此设计一个清晰、美观的主页非常重要。以下是制作主页的详细方法和建议。

主页的基本结构
标题和简介

在主页顶部添加一个简洁的标题和项目简介，让用户快速了解这个 Wiki 的主题。
markdown
复制代码
# Project Title
Welcome to the **Project Name** Wiki! This is your go-to place for all the information about the project, including guides, documentation, and FAQs.
目录 (Table of Contents)

列出所有重要的页面链接，方便用户快速导航：
markdown
复制代码
## Table of Contents
- [Introduction](Introduction)
- [Installation Guide](Installation-Guide)
- [User Manual](User-Manual)
- [API Documentation](API-Documentation)
- [FAQ](FAQ)
快速链接

提供指向常用文档或关键部分的快速链接，比如：
markdown
复制代码
## Quick Links
- [How to Get Started](Getting-Started)
- [Submit an Issue](Submit-Issue)
- [Contributing Guide](Contributing)
图片或徽章

添加项目 Logo 或徽章，提升视觉吸引力：
markdown
复制代码
![Project Logo](https://example.com/logo.png)

![Build Status](https://img.shields.io/badge/build-passing-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)
简介与使用场景

简要描述项目的目标、核心功能或使用场景：
markdown
复制代码
## About This Project
**Project Name** is designed to help you [describe purpose]. It provides features such as:
- Feature 1
- Feature 2
- Feature 3
用户或开发者指引

提供面向用户和开发者的指引链接：
markdown
复制代码
## For Users
- [User Manual](User-Manual)
- [FAQ](FAQ)

## For Developers
- [API Documentation](API-Documentation)
- [Code Contribution Guide](Contribution-Guide)
更新日志或公告

如果需要，可以在主页底部列出最近的更新或重要公告：
markdown
复制代码
## Latest Updates
- **Version 1.2 Released:** Added new features for data processing (2024-11-10).
- **Upcoming:** API V2 launch expected by December 2024.
如何让主页更美观
分层结构清晰

使用 Markdown 标题（# 到 ###）明确层级关系：
markdown
复制代码
# Main Title
## Section Title
### Subsection
使用图标或表格

通过表格展示信息，让内容更直观：

markdown
复制代码
## Feature Comparison
| Feature      | Supported    | Description       |
|--------------|--------------|-------------------|
| Feature A    | ✅           | Details about A   |
| Feature B    | ❌           | Details about B   |
利用 Emoji 图标增加趣味性：

markdown
复制代码
🌟 Highlighted Features:
- 🚀 High Performance
- 🔒 Secure
- 🌱 Sustainable
添加图片

添加图片或示意图，使页面更有吸引力：
markdown
复制代码
## Project Workflow
![Workflow Diagram](https://example.com/workflow.png)
嵌入代码块

使用代码块展示如何开始：
markdown
复制代码
## Quick Start
```bash
git clone https://github.com/username/project.git
cd project
npm install
npm start
保持内容简洁

避免过多冗长的描述，主页应作为引导页面，引导用户到相关页面查看详细信息。
示例：完整主页模板
markdown
复制代码
# Project Name Wiki

Welcome to the **Project Name** Wiki! This is the central hub for all documentation related to the project. Use the links below to navigate through the available resources.

## Table of Contents
- [Introduction](Introduction)
- [Installation Guide](Installation-Guide)
- [User Manual](User-Manual)
- [API Documentation](API-Documentation)
- [FAQ](FAQ)

## Quick Links
- [How to Get Started](Getting-Started)
- [Submit an Issue](Submit-Issue)
- [Contributing Guide](Contributing)

## About This Project
**Project Name** is a [brief description of your project]. It helps you to:
- Solve problem X
- Improve process Y
- Automate task Z

## For Developers
- [API Documentation](API-Documentation)
- [Code Contribution Guide](Contribution-Guide)

## Latest Updates
- **Version 1.2 Released:** Added new features for data processing (2024-11-10).
- **Upcoming:** API V2 launch expected by December 2024.

---

Thank you for using **Project Name**! Feel free to explore and contribute to the project. 😊
通过以上结构与美化技巧，可以让你的 GitHub Wiki 主页简洁大方、内容清晰且吸引用户注意力！






您说：
如何创建导航栏结构，实现有1，2，3，这样的部分
ChatGPT 说：
ChatGPT
在 GitHub Wiki 中，可以通过创建一个侧边栏文件（_Sidebar.md）来实现分层次的导航栏结构。例如，可以设计导航栏为包含 1., 2., 3. 这样的结构，清晰地分组显示内容。以下是详细的步骤和示例：

步骤
创建 _Sidebar.md 文件

在 Wiki 的根目录下，创建一个名为 _Sidebar.md 的文件。
GitHub Wiki 自动识别 _Sidebar.md 文件，并将其作为侧边栏显示。
编写分层次结构

在 _Sidebar.md 文件中使用 Markdown 列表（1.、2. 等）来表示不同部分。可以通过缩进（使用空格或 Tab）实现子部分。
链接页面

使用 [页面名称](页面链接) 格式链接到具体页面。
示例：分层导航栏
以下是一个示例侧边栏结构：

markdown
复制代码
# Navigation

## 1. Introduction
- [1.1 Project Overview](Home)
- [1.2 Objectives](Objectives)
- [1.3 Key Features](Key-Features)

## 2. Getting Started
- [2.1 Installation Guide](Installation-Guide)
- [2.2 Configuration](Configuration)
- [2.3 Quick Start](Quick-Start)

## 3. Documentation
- [3.1 User Manual](User-Manual)
- [3.2 API Documentation](API-Documentation)
- [3.3 FAQ](FAQ)

## 4. Advanced Topics
- [4.1 Customization](Customization)
- [4.2 Performance Tuning](Performance-Tuning)
- [4.3 Debugging](Debugging)

## 5. Contribution
- [5.1 How to Contribute](Contribution)
- [5.2 Coding Guidelines](Coding-Guidelines)
- [5.3 Submit Issues](Submit-Issues)
效果解读
数字结构
数字（1., 2., 3.）清晰地分组了不同主题，例如 “Introduction,” “Getting Started,” 和 “Documentation”。

子部分缩进
子部分（如 1.1, 1.2）通过缩进实现，显示出分层结构的层级关系。

链接页面
每一项都链接到相应的 Wiki 页面，用户可以直接点击跳转。

注意事项
确保链接名称与页面名称一致

页面名称区分大小写。如果页面名为 Installation Guide.md，链接必须写为 [Installation Guide](Installation-Guide)，并注意空格转为短横线。
格式一致性

使用 Markdown 的标题（#, ## 等）和列表（- 或数字）来维持整洁的排版。
定期更新

如果增加或删除了页面，记得同步更新 _Sidebar.md 文件。
最终效果
当你在 GitHub Wiki 中添加 _Sidebar.md 后，左侧导航栏会自动加载这段结构。用户可以快速定位到各个页面，所有部分都有清晰的编号，层级分明，提升可读性和使用体验。






您说：
如何创建呀
ChatGPT 说：
ChatGPT
在 GitHub Wiki 中创建一个侧边栏（_Sidebar.md 文件）需要按照以下步骤操作。你可以直接通过 GitHub 的界面完成。

步骤 1: 打开 Wiki 页面
进入你的 GitHub 仓库。
点击上方的 Wiki 标签。如果是首次创建 Wiki，点击 Create the first page 按钮。
步骤 2: 创建 _Sidebar.md 文件
在 Wiki 界面右上角，点击 New Page 按钮。
在页面标题栏输入文件名为 _Sidebar.md。
注意：文件名必须是 _Sidebar.md，这是 GitHub Wiki 识别侧边栏的关键。

步骤 3: 编写侧边栏内容
在 _Sidebar.md 文件中使用 Markdown 编写分层导航内容。例如：

markdown
复制代码
# Navigation

## 1. Introduction
- [1.1 Project Overview](Home)
- [1.2 Objectives](Objectives)
- [1.3 Key Features](Key-Features)

## 2. Getting Started
- [2.1 Installation Guide](Installation-Guide)
- [2.2 Configuration](Configuration)
- [2.3 Quick Start](Quick-Start)

## 3. Documentation
- [3.1 User Manual](User-Manual)
- [3.2 API Documentation](API-Documentation)
- [3.3 FAQ](FAQ)
[1.1 Project Overview](Home) 中的 Home 是你 Wiki 页面标题的名称。
确保你链接的页面已经存在，或者稍后创建对应的页面。
步骤 4: 保存文件
输入内容后，点击页面底部的 Save Page 按钮。
GitHub 会自动将 _Sidebar.md 文件设置为侧边栏内容，显示在所有 Wiki 页面左侧。
步骤 5: 测试和调整
点击 Wiki 页面左侧的侧边栏，检查链接是否正常。
如果有链接错误，确保：
页面名称拼写正确。
如果标题中有空格，GitHub 会自动替换为短横线（-），例如 Installation Guide 会变成 Installation-Guide。
进阶优化
图标与美化
在侧边栏中添加图标或 Emoji：

markdown
复制代码
## 🚀 Quick Links
- [🔧 Setup Guide](Setup-Guide)
- [📚 Documentation](Documentation)
- [❓ FAQ](FAQ)
折叠内容
GitHub Wiki 本身不支持折叠导航，但可以通过更细的分组模拟折叠效果。

完成上述操作后，你的 GitHub Wiki 就有了一个带数字分层的导航栏，用户可以通过左侧导航快速访问各个页面！






您说：
那如何创建Home页面
ChatGPT 说：
ChatGPT
在 GitHub Wiki 中创建一个 Home 页面非常简单，这是 Wiki 的默认主页，用户访问 Wiki 时会首先看到它。以下是创建 Home 页面的步骤：

步骤 1: 打开 Wiki
进入你的 GitHub 仓库。
点击顶部的 Wiki 标签。
如果你还没有设置 Wiki，会提示你创建一个页面，点击 Create the first page。
如果已经有页面，直接进入 Wiki 主界面。
步骤 2: 创建 Home 页面
在 Wiki 的主界面，点击右上角的 New Page 按钮。
在页面标题栏输入 Home 作为页面名称（这是 GitHub Wiki 的默认主页文件名）。
确保文件名完全是 Home，且不包含其他字符。
步骤 3: 编写主页内容
在页面内容框中使用 Markdown 编写你的主页内容。例如：

markdown
复制代码
# Welcome to the Project Wiki

This is the central hub for all documentation related to **Project Name**. Use the navigation menu on the left to explore different sections.

## 📌 Table of Contents
1. [Project Overview](Home)
2. [Installation Guide](Installation-Guide)
3. [User Manual](User-Manual)
4. [API Documentation](API-Documentation)
5. [FAQ](FAQ)

## 🚀 Quick Start
- [Getting Started](Getting-Started)
- [Submit an Issue](Submit-Issue)
- [Contribution Guidelines](Contributing)

## About the Project
**Project Name** is designed to help you [brief description of the purpose]. Key features include:
- Feature 1
- Feature 2
- Feature 3

Feel free to explore and contribute to make this project even better!
步骤 4: 保存页面
输入完成后，点击页面底部的 Save Page 按钮。
这会将页面保存为 Wiki 的 Home 页面，并将其设置为默认主页。
步骤 5: 测试与调整
访问 Wiki 时，确认是否自动加载到 Home 页面。
如果你有导航栏（通过 _Sidebar.md 创建），确保导航栏的链接指向 Home 页面是正确的。
优化建议
保持简洁：
主页应简要介绍项目，并提供清晰的链接指向更详细的页面。避免放太多技术细节。

使用图标与徽章：
添加项目徽标、状态徽章、或其他视觉元素提升主页的美观度：

markdown
复制代码
![Project Logo](https://example.com/logo.png)

![Build Status](https://img.shields.io/badge/build-passing-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)
高效导航：
包括快速导航链接和项目简介，帮助用户轻松找到关键内容。

示例完整主页内容
markdown
复制代码
# Welcome to the **Project Name** Wiki

This Wiki serves as the central hub for all documentation related to **Project Name**. Use the links below to navigate through the resources.

## 📚 Table of Contents
1. [Introduction](Introduction)
2. [Installation Guide](Installation-Guide)
3. [User Manual](User-Manual)
4. [API Documentation](API-Documentation)
5. [FAQ](FAQ)

---

## 🚀 Quick Start
- [Setup Guide](Setup-Guide)
- [How to Contribute](Contribution)
- [Submit an Issue](Submit-Issue)

---

## About This Project
**Project Name** is a [brief description of the project]. The goal of this project is to [state purpose]. Key features include:
- 🌟 Feature 1
- 🚀 Feature 2
- 🔒 Feature 3

Feel free to explore, use, and contribute to make this project even better!
按照以上步骤，你的 Home 页面将作为 Wiki 的默认入口，内容简洁、结构清晰，能帮助用户快速了解和使用项目。






您说：
### Data Collection Process

We collected data on greenhouse gas emissions from office buildings through multiple channels and integrated it into a standardized format. The process is outlined below:

1. **Public Databases and Government Reports**  
   Data was sourced from publicly available databases provided by international and local government agencies, energy regulators, and environmental organizations. These authoritative sources include institutions like the International Energy Agency (IEA) and local environmental agencies (e.g., NEA).

2. **Academic Studies and Industry Reports**  
   To supplement missing emission factors, especially for Scope 3 emissions related to office building operations (e.g., waste management, business travel), we referred to recent academic studies and industry white papers.
Data Acquisition from Public Databases
Collected energy consumption and emissions data from publicly available databases, such as:
U.S. Environmental Protection Agency (EPA): ENERGY STAR Portfolio Manager dataset for building energy performance.
Global Building Performance Network (GBPN): Insights on building energy use and emissions trends.
Local Government Portals: Data on city-specific building codes and emission statistics.3. **Self-Reported Data from Enterprises**  
   We gathered self-reported operational data from office building operators, including detailed energy usage for electricity, water, and natural gas. These were used to calculate both direct and indirect emissions.

4. **Third-Party Monitoring Platforms**  
   To ensure broader and more up-to-date coverage, we utilized data from third-party carbon emission monitoring platforms, focusing on emissions data across different regions and building types for comparison and enrichment.

5. **Data Integration and Standardization**  
   The collected data underwent unit conversion, duplicate cleaning, and missing value handling to ensure consistency. All data were unified into comparable metrics (e.g., kg CO₂e). We then restructured the data based on metrics like functional floor area and energy use intensity, ensuring its suitability for greenhouse gas emissions modeling and analysis.

By following this multi-faceted data collection and integration process, we established a comprehensive and reliable dataset to support the analysis of greenhouse gas emissions from office buildings
ChatGPT 说：
ChatGPT
Data Collection Process
We collected data on greenhouse gas emissions from office buildings through multiple channels and integrated it into a standardized format. The process is outlined below:

Public Databases and Government Reports
Data was sourced from publicly available databases provided by international and local government agencies, energy regulators, and environmental organizations. These authoritative sources include institutions such as:

U.S. Environmental Protection Agency (EPA): ENERGY STAR Portfolio Manager dataset for building energy performance.
Global Building Performance Network (GBPN): Insights on building energy use and emissions trends.
Local Government Portals: Data on city-specific building codes and emission statistics.
Academic Studies and Industry Reports
To supplement missing emission factors, especially for Scope 3 emissions related to office building operations (e.g., waste management, business travel), we referred to:

Recent academic studies.
Industry white papers that provided additional insights on energy usage patterns and emissions.
Self-Reported Data from Enterprises
We gathered operational data directly from office building operators, including:

Detailed energy consumption records for electricity, water, and natural gas.
These data points were crucial for calculating both direct (Scope 1) and indirect (Scope 2) emissions.
Third-Party Monitoring Platforms
To ensure broader and more up-to-date coverage, we utilized third-party carbon emission monitoring platforms. These platforms provided:

Emission data across diverse regions and building types.
Benchmarks to compare and enrich our collected data.
Data Integration and Standardization
After data collection, we applied a rigorous integration process:

Unit conversion to standardize metrics (e.g., kg CO₂e).
Cleaning of duplicates and handling missing values for consistency.
Restructuring the data based on metrics such as functional floor area and energy use intensity, ensuring suitability for greenhouse gas emissions modeling and analysis.
By following this multi-faceted data collection and integration process, we established a comprehensive and reliable dataset to support the analysis of greenhouse gas emissions from office buildings. This approach ensures the accuracy and robustness of our research outcomes.






您说：
不要第5点 并转换成markdown写在wiki中
ChatGPT 说：
ChatGPT
以下是去掉第5点后的内容，并以 Markdown 格式适合用于 GitHub Wiki：

markdown
复制代码
# Data Collection Process

We collected data on greenhouse gas emissions from office buildings through multiple channels. The process is outlined below:

## 1. Public Databases and Government Reports
Data was sourced from publicly available databases provided by international and local government agencies, energy regulators, and environmental organizations. These authoritative sources include:
- **U.S. Environmental Protection Agency (EPA):** ENERGY STAR Portfolio Manager dataset for building energy performance.
- **Global Building Performance Network (GBPN):** Insights on building energy use and emissions trends.
- **Local Government Portals:** Data on city-specific building codes and emission statistics.

## 2. Academic Studies and Industry Reports
To supplement missing emission factors, especially for Scope 3 emissions related to office building operations (e.g., waste management, business travel), we referred to:
- Recent academic studies.
- Industry white papers that provided additional insights on energy usage patterns and emissions.

## 3. Self-Reported Data from Enterprises
We gathered operational data directly from office building operators, including:
- Detailed energy consumption records for electricity, water, and natural gas.
- These data points were crucial for calculating both direct (Scope 1) and indirect (Scope 2) emissions.

## 4. Third-Party Monitoring Platforms
To ensure broader and more up-to-date coverage, we utilized third-party carbon emission monitoring platforms. These platforms provided:
- Emission data across diverse regions and building types.
- Benchmarks to compare and enrich our collected data.