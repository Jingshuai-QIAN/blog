# How to read and choose a license on GitHub

**English** | [简体中文](README.zh.md)

First published on 2026-12-24

You add PDF export to a Python project on GitHub that turns CSV files into reports. A paying customer wants to change the layout. Do you have to give them the source for your new feature?

**What did they download, the installer or just a PDF?** All eight licenses here allow commercial use, including selling copies. Even giving one customer a free copy of the program counts as distribution.

## Same report generator, different delivery methods

Suppose you added PDF export directly to the original program. Who must be able to get the source for your version? Assume the PDF contains only report data and formatting.

| License | Paid installer download | Online PDF generation only |
| --- | --- | --- |
| [MIT](https://opensource.org/license/mit) | Nobody else | Nobody else |
| [GPL-3.0](https://opensource.org/license/gpl-3-0) | Customers with download access | Nobody else |
| [AGPL-3.0](https://opensource.org/license/agpl-3-0) | Customers with download access | **Everyone interacting remotely with your version** |

When customers generate reports online, they receive no copy of the server program. Under [GPL Section 0](https://opensource.org/license/gpl-3-0), that interaction alone doesn’t require you to share its source. Check distribution terms separately for any JavaScript sent to their browsers.

Under [AGPL Section 13](https://opensource.org/license/agpl-3-0), your modified version must prominently offer those users free access to its [corresponding source](#who-gets-the-corresponding-source-under-the-gpl). Try putting a “Download source for this version” link next to “Generate report.” Running the **unmodified** program online alone doesn’t trigger that requirement. If customers can also download the installer, check both columns.

## If I can see and download the code, can I reuse it?

[Section D.5 of GitHub’s Terms of Service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#5-license-grant-to-other-users) lets you view a public repository and fork it on GitHub. To turn the code into a product, check the **license**. It tells you what the rights holder allows and under what conditions. Authors generally retain [copyright](https://www.wipo.int/en/web/copyright) when they grant permission.

**Can’t find a license?** Check the `README`, file headers, subdirectories and release package for your version. Without a grant of permission, [default copyright rules apply](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository). A download button alone gives you no right to copy code outside GitHub, modify it, use it commercially or redistribute it. For uses beyond what the platform terms and applicable law allow, get permission or choose a project with clear terms.

All eight licenses here let you run the program and change column headings for private use without uploading your changes or sending them to the author. Keep the original copyright and license notices.

### What notices do I need for one function?

A comment above `format_amount()` in `report.py` says “From CashFmt.” Find the version of CashFmt the project used and check which license covers the function.

Suppose it’s MIT. Keep the copyright and permission notices in copies or substantial portions of the software. **MIT sets no minimum line count.** Ten lines might qualify if they contain the core logic for rounding, zero padding and grouping digits.

“From CashFmt” tells your colleague where the function came from. They still need to know who owns the copyright and what the owner allows. When sending a ZIP, put the full license with its original copyright notice in `CashFmt-LICENSE.txt` alongside your `my_report.py`.

## How do eight common software licenses differ?

### Permissive licenses

If you’re happy for others to sell closed-source versions, start with these four. All let you ship an installer and keep the source for your changes private.

| License | What to check when shipping |
| --- | --- |
| [MIT](https://opensource.org/license/mit) | Short terms. Include the full license with the original copyright notice, as in the [CashFmt example](#what-notices-do-i-need-for-one-function). |
| [BSD-2-Clause](https://opensource.org/license/bsd-2-clause) | Keep the copyright notice, conditions and disclaimer in source distributions. For binaries, put them in the documentation or other accompanying materials. |
| [BSD-3-Clause](https://opensource.org/license/bsd-3-clause) | Adds a condition to BSD-2-Clause. Using the copyright holder’s or contributors’ names to endorse or promote derived products requires specific prior written permission. |
| [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) | Includes an explicit patent grant. Ship the full license, prominently mark each changed file and check source notices and `NOTICE`. |

<details>
<summary>Which patents does Apache-2.0 cover? Which notices do I keep?</summary>

Suppose a contributor adds a PDF compression algorithm and holds a patent covering it. MIT has no explicit patent grant. [Apache-2.0 Section 3](https://www.apache.org/licenses/LICENSE-2.0) sets two conditions for each patent claim, which defines the scope of protection. The contributor must be able to license it, and the contribution must necessarily infringe it, either alone or combined with the work to which it was submitted. An unrelated patent on printing falls outside the grant.

If you file patent litigation alleging that the work or an incorporated contribution directly infringes your patent or contributes to infringement, the Apache patent licenses you received for that work terminate when you file.

Assume adding PDF export creates a derivative work. Under Section 4, retain all applicable copyright, patent, trademark and attribution notices in the source you distribute. If the original release includes a `NOTICE` file, include a readable copy of the relevant attribution notices, for example in your own `NOTICE` file or documentation.

</details>

### Copyleft licenses

What if you want customers to be able to change the program and pass their versions along? **Copyleft** requires you to preserve those rights for recipients under the conditions the license specifies. Which parts do you want them to be able to change?

#### Same installer, different boundaries under the MPL and GPL

You add an export button to the original `report.py` and write `pdf_layout.py` to handle layout. Assume the layout module and report generator form one program. How much source must you provide under the original terms if the project uses the MPL? What if it uses the GPL instead?

| Code in the installer | [MPL-2.0](https://www.mozilla.org/en-US/MPL/2.0/) | [GPL-3.0](https://opensource.org/license/gpl-3-0) |
| --- | --- | --- |
| Modified `report.py` | Entire file | Entire file |
| Your own layout module, calling the original code | **May use other terms** | **GPL as part of the program** |
| Same module, now containing copied code covered by the original license | Entire file | Entire file |
| Independent CSV validator bundled alongside the program | May use other terms | May use other terms |

With the **MPL**, check which files contain covered code. With the **GPL**, moving the export feature into a separate file still leaves it part of the same program. Putting two independent programs in one installer doesn’t by itself bring the other one under the GPL.

<details>
<summary>How do customers get the MPL source?</summary>

When shipping source, keep license and copyright notices, identify the MPL-covered source and tell customers where to find the terms. When shipping an executable, tell customers how to get those files’ MPL source promptly by reasonable means. Charge at most the cost of distributing the source. For instance, put a free download link for the matching version in the installation instructions. See [MPL Sections 1.10 and 3.1–3.4](https://www.mozilla.org/en-US/MPL/2.0/) and [Mozilla’s examples](https://www.mozilla.org/en-US/MPL/2.0/FAQ/).

</details>

#### Who gets the corresponding source under the GPL?

Your customer looks for the PDF export code on the original author’s GitHub page. **A link to that repository leaves them without the feature they want to change.**

[GPL Section 6](https://opensource.org/license/gpl-3-0) requires corresponding source or a compliant way to get it even when you redistribute an unchanged binary. Your options depend on how you deliver it. Under Section 6(d), for example, give customers who can download `report.exe` equally convenient access to the source on the same paid download page at no extra charge. They can download just the installer. You don’t have to publish your company repository or send changes to the author.

**Corresponding source** includes the code, packaging scripts and interface definition files needed to build, install, run and modify this version. General-purpose tools and qualifying system libraries are usually excluded. Try rebuilding from the source you plan to ship. Can you still export a PDF?

Include the full GPL, keep copyright and license notices and warranty disclaimers, and prominently mark and date your changes. Customers can modify, redistribute and even sell copies under the GPL. You can’t make them promise to keep the program to themselves.

#### Can I keep my application closed if I only use a PDF library?

Suppose you wrote the application and a customer fixed a layout bug in the library. With an [LGPL-3.0](https://opensource.org/license/lgpl-3-0) library, your application can stay closed if you meet Section 4 and the other applicable conditions. The key question is **can customers use their fix with your application?**

<details>
<summary>What must I ship with an LGPL library? What if customers can’t replace pdf.dll?</summary>

Linking connects the application to the library so it can call the library’s functions. For a PDF library compiled to machine code, Section 4 offers two routes.

| How the application uses the library | How customers use their fix |
| --- | --- |
| Loads `pdf.dll` at runtime (dynamic linking) | The application must work with a modified library that preserves the interface. Accepting only DLLs you signed would block this route. |
| Incorporates library code into the executable (static linking) | Provide the relevant library source, application object files and any other necessary materials and tools. Allow customers to relink with their modified library to build a new executable. |

When distributing the combined work, prominently identify the library and its LGPL coverage. Include both GPL and LGPL texts. If the running program displays copyright notices, include the library’s copyright notice and point users to the license texts.

If you ship a library binary, make its corresponding source available, including your changes. Your terms must allow customers to modify the library code in the combined work and reverse engineer it to debug those changes. For devices with preinstalled software, check whether GPL Section 6 requires information for installing and running modified versions.

</details>

A **GPL library** comes without the extra permission in LGPL Section 4. If the application and library form one program based on GPL code, license the whole program under the GPL when distributing it. Consider how they exchange data, whether they share internal data structures and whether they can work independently. A Python `import` or the label “plugin” rarely settles it. Check for a separate linking exception from the author too.

## What to check before publishing or reusing code

**If you’re the author**

1. Check what you can license. Review joint contributions, third-party libraries, fonts, images, documentation, data and model weights separately.
2. Put the completed `LICENSE` at the repository root, link to it from the `README` and list exceptions. For the GPL family, specify whether you allow only the named version or later versions too.
3. Download your ZIP, Python package or container image. Check the license, third-party notices and source instructions. For online services, test the source link with an ordinary account.

**If you’re downloading or integrating the project**

1. Save the repository URL, tag or commit ID and matching license files. Check what customers receive, including dependencies and browser scripts.
2. Can you meet all the terms together? You can incorporate an MIT function into a GPL program, keep the original copyright and permission notices and distribute the whole under the GPL. Shipping a modified GPL program with only an MIT license fails the GPL’s conditions.
3. When in doubt, describe your plans to the rights holder. “I’d like to modify `report.py` from version 2.0 and ship it with a paid, closed-source desktop application. Can you license it for that use? Which notices should I include?”

Check the actual terms for your version, any exceptions and applicable law. If you’re unsure whether a function is a substantial portion or whether an application and library form one work, especially before a commercial release, ask a qualified professional to review the code, how the parts interact and what you plan to ship.
