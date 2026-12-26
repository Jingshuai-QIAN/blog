# How to read and choose a license on GitHub

**English** | [简体中文](README.zh.md)

First published on 2026-12-24

Suppose you find a Python project on GitHub that turns CSV files into reports. The questions you ask depend on which side of the project you’re on.

- **As a user**, can I download it for free and generate reports? Can I change the layout? Can I use it in a product my company sells?
- **As the author**, if I make the code public, can someone sell it as is? Can I ask them to keep my name on it? If they change the code, which changes do they have to share?

A **license** sets out the permissions granted by the rights holder, the person or organization entitled to license the code. It tells you what you can do, what the permission covers and what conditions you have to meet.

Authors generally retain [copyright](https://www.wipo.int/en/web/copyright) when they let others use their code. That includes the right to decide whether others may copy, modify or distribute their work. GitHub hosts the project and offers license templates. The terms the project actually adopts determine what you can do.

## If I can see and download the code, can I reuse it?

| What you want to do | What to check first |
| --- | --- |
| Read the code on GitHub or click Fork | [Section D.5 of GitHub’s Terms of Service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#5-license-grant-to-other-users) allows you to view a public repository and make a copy on the platform. |
| Download it with `git clone` or Download ZIP and run it locally | Your choice of download method doesn’t change the terms. All four [permissive licenses](#permissive-licenses) and four [copyleft licenses](#copyleft-licenses) below let you try generating a report from a CSV file on your computer. |
| Change the code for your own use | Say you translate the report’s column headings from English to Chinese and run it only on your computer. None of these eight licenses requires you to upload the changes to GitHub or send them to the author. Keep the original copyright and license notices. |
| Copy a function into your project | Trace it back to the project and file it came from, then check what the license allows and requires. See the [MIT example](#what-notices-do-i-need-for-one-function). |
| Give a customer source code, an installer or a container image | Giving someone a copy is a form of distribution. Even if you give it to just one customer for free, check whether you need to include the license or provide source code. |
| Let customers use it through a website or API | If you changed the server software, check [what the AGPL requires for online services](#what-does-the-agpl-require-for-online-services). If you also send JavaScript to the customer’s browser, check the distribution terms for those files separately. |

**Can’t find a license?** Check the `README`, file headers, subdirectories and release package for the version you use. If you still can’t find a grant of permission, default copyright rules apply. A download button alone doesn’t tell you whether you may copy the code outside GitHub, modify it, use it commercially or redistribute it. If your plans go beyond what the platform terms and applicable law allow, get permission from the rights holder or choose a project with clear terms. If you want people to feel comfortable using your project, spell out what you allow. See [GitHub’s guidance on unlicensed repositories](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository).

### What notices do I need for one function?

You spot a function called `format_amount()` in the report project’s `report.py` and want to copy it. A comment above it says it came from CashFmt. The function may still be subject to CashFmt’s terms. Look up the version of CashFmt the project used and find the license that covers this function. The report project’s own license only tells you part of the story.

**Do I really have to check for ten lines?** Yes. Suppose the function is under the [MIT License](https://opensource.org/license/mit). If you copy all of CashFmt, you need to keep its copyright and permission notices. What if you copy only `format_amount()`, but those ten lines contain the core logic for rounding, zero padding and grouping digits? They might constitute a substantial portion of the software, in which case you need both notices too. MIT sets no minimum line count.

**Is “Code from CashFmt” enough?** That tells people where the code came from. When the notices are required, recipients also need to see who owns the copyright and what the owner allows them to do.

Suppose you’ve copied the function into `my_report.py` and want to send it to a colleague. Copy the entire CashFmt `LICENSE` file, rename it `CashFmt-LICENSE.txt` and put it in the ZIP alongside `my_report.py`. A comment above the function can help your colleague find the terms.

```python
# format_amount() comes from CashFmt. See CashFmt-LICENSE.txt.
```

## How do eight common software licenses differ?

You add PDF export to the report generator and sell the installer. A customer wants to adjust the PDF layout. They open the original author’s GitHub repository and find no PDF export code. Can you sell just the installer and keep your changes to yourself?

- **All eight licenses allow commercial use, including selling copies.** A company might generate reports internally, sell the software or charge a monthly fee for an online service.
- The **closed-source** question is whether you can give customers just the program they can run and keep the source code they would need to read and change it.

### Permissive licenses

If you’re happy for others to sell closed-source versions as long as they meet conditions such as keeping copyright notices and including the terms, start with these four licenses. None of them, by itself, requires you to give customers the source code for your changes.

Passing software you received on to a customer is **redistribution**, whether you change it or pass it on as is. This table assumes you deliver a modified version. Each license name links to the full text.

| License | What to check when delivering the report generator |
| --- | --- |
| [MIT](https://opensource.org/license/mit) | Keep the copyright and permission notices in copies or substantial portions of the software. |
| [BSD-2-Clause](https://opensource.org/license/bsd-2-clause) | Keep the copyright notice, conditions and disclaimer. The license spells out where to put them for source and binary distributions. |
| [BSD-3-Clause](https://opensource.org/license/bsd-3-clause) | In addition to the two BSD clauses, check how your marketing uses the names of the copyright holder and contributors. |
| [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) | Include the license, identify changes and review notices in the source and the original project’s `NOTICE` file. |

#### MIT or one of the BSD licenses?

Open a project’s license file and you’ll often find three things. The **copyright notice** names the owner. The **permission notice** explains what you may do and under what conditions. The **disclaimer** says the author gives no guarantee that the software will work for you and limits liability where the law permits. If the program miscalculates an amount and you seek compensation, the disclaimer may matter.

In this example, MIT and BSD-2-Clause work much the same way. With MIT, include the full license with the original copyright notice, as in the [function example](#what-notices-do-i-need-for-one-function). With BSD-2-Clause, keep all three items in the source when distributing source code. When shipping a binary such as `report.exe`, include them in the documentation or other accompanying materials. A `ThirdPartyNotices.txt` file in the installer is one option.

As an author, you might choose MIT for brevity or BSD-2-Clause to spell out the two forms of distribution separately. Consider BSD-3-Clause if you also want an explicit limit on using your name to promote products. Crediting a project and its copyright holder in the documentation is one thing. Claiming “The original author recommends this product” on a sales page is another. The third clause requires specific prior written permission to use the copyright holder’s or contributors’ names to endorse or promote a product derived from the software.

#### What does Apache-2.0 add?

Suppose a contributor adds a PDF compression algorithm and holds a patent covering it. Permission to copy the code may still leave you needing permission to use the patented technology.

MIT has no explicit patent grant. [Section 3 of Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) does. A patent can contain several claims, each defining the scope of a protected invention. Ask two questions about a claim. Can the contributor license it? Would the contribution necessarily infringe it, either on its own or combined with the work to which it was submitted? Both must be true for the grant to cover it. A separate patent on an unrelated printing technique doesn’t come along for the ride.

The grant can terminate. Suppose you sue another company, alleging that the report generator or a contribution incorporated into it directly infringes your patent or contributes to infringement. The patent licenses you received under Apache-2.0 for that work terminate when you file that litigation. Authors who want to make the grant and its termination explicit might consider Apache-2.0.

If you distribute the generator, also read [Section 4](https://www.apache.org/licenses/LICENSE-2.0). Adapting an existing work and adding original material may create a **derivative work**. Assume that designing and implementing PDF export in the original program creates one. Here’s what to check.

1. **Give the customer the full Apache-2.0 license.** Put a prominent notice in each file you changed. For instance, note at the top of `report.py` that you added PDF export.
2. **Check the source you distribute.** Retain the original copyright, patent, trademark and attribution notices that still apply.
3. **Look for a `NOTICE` file in the original release.** Projects use it to collect attribution notices. If there is one, include a readable copy of the relevant attribution notices with your version, for example in its `NOTICE` file or documentation.

### Copyleft licenses

Back to the customer who wants to change the PDF layout. What if the author wants customers to get the code, change it themselves and pass their versions along? That’s where **copyleft** comes in. The original project is often called “upstream.” People and projects that receive or build on it are “downstream.” Under the conditions set out in the license, copyleft requires you to preserve rights such as modification and redistribution for downstream recipients.

Which source files does the customer get? Start by asking whether you used a few files, a library or the entire report generator.

| License | What the author wants people to be able to change | First question when you distribute it |
| --- | --- | --- |
| [MPL-2.0](https://www.mozilla.org/en-US/MPL/2.0/) | MPL-covered files, including changes to them | Which files contain MPL code? |
| [LGPL-3.0](https://opensource.org/license/lgpl-3-0) | The library the application uses | Can customers change the library and use their version with the application? |
| [GPL-3.0](https://opensource.org/license/gpl-3.0) | The entire modified program you distribute | Which parts form a single program with the original? |
| [AGPL-3.0](https://opensource.org/license/agpl-3-0) | Both the program customers receive and the modified version they use over a network | Can online users get the source for that version even if you never ship an installer? |

#### MPL follows the files that contain the original code

Suppose the report generator uses MPL-2.0. You add an export button in `report.py` and write a separate `pdf_layout.py` to handle layout.

- If you put the button code in the original `report.py`, make the entire modified file available under the MPL when you distribute it, including the code you added.
- If you wrote `pdf_layout.py` independently and it only calls the original program’s functions without containing MPL code, you can generally choose another license for it or keep it closed.
- If you copy MPL-covered code from `report.py` into `pdf_layout.py`, you also need to make the new file’s source available under the MPL. Renaming it changes nothing.

When distributing source, keep the original license and copyright notices, identify the MPL-covered source and tell customers where to find the terms. When shipping an executable, tell customers how to obtain the MPL source of those files by reasonable means in a timely manner. You may charge at most the cost of distributing the source to them. For instance, put a free download link for the matching version in the installation instructions. See [MPL Sections 1.10 and 3.1–3.4](https://www.mozilla.org/en-US/MPL/2.0/) and [Mozilla’s examples](https://www.mozilla.org/en-US/MPL/2.0/FAQ/).

#### LGPL lets customers replace a library

This time you wrote the report application yourself and used an LGPL-3.0 PDF library. A customer fixed a layout bug in the library. How can they get your application to use their fix?

Connecting an application to a library so it can call the library’s functions is called **linking**. For a PDF library compiled to machine code, [LGPL Section 4](https://opensource.org/license/lgpl-3-0) offers two routes.

- **Dynamic linking.** The application loads a shared library such as `pdf.dll` on the customer’s computer at runtime. For this route to work, the application must keep working with a modified library that preserves the interface, including function names, parameters and return values. Shipping a separate DLL won’t help if your application accepts only a copy you signed.
- **Provide materials for relinking.** If you compiled the library into the executable when you built it (static linking), customers can’t just swap out the library file. You can provide the corresponding source for the library, the application’s compiled but unlinked object files, and the necessary tools or instructions. Allow customers to combine these files with their modified library to build a new executable. That’s relinking.

The application itself can stay closed source if you meet Section 4 and the other applicable conditions. When distributing the combined work, prominently identify the library and its LGPL coverage. Include both the GPL and LGPL texts, since LGPL-3.0 adds permissions to GPL-3.0. If the program displays copyright notices while it runs, include the library’s copyright notice and point users to the license texts.

If you ship a binary of the library, also make its [corresponding source](#who-gets-the-corresponding-source-under-the-gpl) available, including your changes. For example, offer a free source download on the installer’s download page. Your application terms must allow customers to modify the library code in the combined work and reverse engineer it to debug those changes. Reverse engineering here means examining how the compiled program works. When shipping devices with preinstalled software, check whether GPL Section 6 requires information for installing and running a modified version.

#### GPL depends on whether you ship one program or several

Suppose you add PDF export directly to the GPL-3.0 report generator. Under [GPL Section 5](https://opensource.org/license/gpl-3-0), when you give customers that modified program, license the whole modified version to them under the GPL, including PDF export. Moving the feature into a separate file doesn’t by itself let you keep it closed.

Now suppose the installer also contains an independent CSV validator. Users can run it on its own to check their data, and the two programs don’t form a larger program. Putting them in one installer doesn’t by itself bring the validator under the GPL.

What if you use a GPL library? Can you keep your application closed as you might with the LGPL? The GPL itself has no equivalent of the permission in LGPL Section 4. If the application and library form one program based on GPL code, distribution requires licensing that whole program under the GPL. Consider how the parts exchange data, whether they share internal data structures and whether they can work independently. A Python `import`, the label “plugin” or the way two processes call each other rarely settles the question on its own. Check whether the library’s author grants a separate linking exception that permits other application terms under specific conditions.

#### Who gets the corresponding source under the GPL?

Even when distributing an unchanged GPL binary, you need to supply corresponding source or a way to obtain it that meets Section 6. The options depend on how you deliver the software.

Suppose you put your modified `report.exe` behind a paid download page. Under [GPL Section 6(d)](https://opensource.org/license/gpl-3.0), you can give customers who can download the installer equally convenient access to the source on the same page at no extra charge. They can choose to download just the installer. With this approach, you don’t need to make your company repository public on GitHub or send your changes upstream.

**Corresponding source** includes the code needed to generate, install, run and modify this program, including your PDF export code, necessary packaging scripts and interface definition files. General-purpose development tools and system libraries that meet the license’s definition are usually excluded. A link to the original project leaves customers without your export feature. Try rebuilding the package from the source you plan to deliver and check that the feature works.

Include the full GPL, keep copyright and license notices and warranty disclaimers, and prominently identify and date your changes. Customers can modify and redistribute the program under the GPL, even for a fee. You can charge for downloads, but you can’t also make customers promise to use it only themselves and never pass it on.

### What does the AGPL require for online services?

Now you deploy your modified report generator on a server. Customers upload a CSV file through a website and download only the resulting PDF. Assume the PDF contains the report data and layout, with no program code.

Under [GPL-3.0 Section 0](https://opensource.org/license/gpl-3.0), users who only interact with the program over a network receive no copy of it. That interaction alone doesn’t require you to give them the server program’s source code.

If you modified an AGPL-3.0 report generator, [AGPL Section 13](https://opensource.org/license/agpl-3-0) requires you to prominently offer every user interacting with that version remotely over a network access to its [corresponding source](#who-gets-the-corresponding-source-under-the-gpl) at no charge. For example, put a “Download source for this version” link beside the button that generates the report and let users download it directly from the server.

This Section 13 requirement depends on your having modified the program. If you deploy it unchanged, running an online service alone doesn’t mean you must add a source download link. If customers can also download the program to run on their own servers, check the distribution terms separately.

## Same report generator, different delivery methods

Assume you added PDF export directly to the original program. Who must be able to get the source for the new feature?

| How you use the modified version | MIT | GPL-3.0 | AGPL-3.0 |
| --- | --- | --- | --- |
| Run it only on your computer | Nobody else | Nobody else | Nobody else |
| Offer an installer on a paid download page | You can keep it closed | Give customers access to corresponding source, for example alongside the installer | As with GPL, customers get access to corresponding source |
| Let customers generate reports only online | No source required for users | No source required for users | Prominently offer users a free download of corresponding source |

As an author, think about who you want to be able to improve the generator. If you want people who receive the installer to be able to change it, consider the GPL. If you want online users to have that opportunity too, consider the AGPL. If you want to keep improvements to particular files or libraries available, compare the [MPL and LGPL](#copyleft-licenses).

## What to check before publishing or reusing code

### If you’re the author

1. **Check what you can license.** Look beyond the code you wrote to joint contributions, third-party libraries, documentation, images, data and model weights. You might choose MIT for your report generator and still need to check whether the fonts in the package permit redistribution.
2. **Say which terms cover which files.** Usually you put the full text in a `LICENSE` file at the repository root, fill in the details the template calls for, link to it from the `README` and list exceptions. For the GPL family, specify whether only the named version or later versions too are allowed.
3. **Open the actual release.** Download your ZIP, Python package or container image. Can someone away from the GitHub page still find the license, third-party notices and instructions for obtaining any required source? For an online service, try the source link with an ordinary user account.

### If you’re downloading or integrating the project

1. **Record the version and origin.** Save the repository URL, release tag or commit ID, and license files for that version. Check individual files and dependencies as well as the badge on the home page.
2. **List what others receive.** Check private use, distribution of copies and online services separately. Include libraries in the installer and scripts sent to browsers along with the main program.
3. **Check license compatibility.** Can you meet all the terms when distributing the combined code? For example, you can incorporate an MIT function into a GPL program, keep the original copyright and permission notices and distribute the whole under the GPL. Going the other way, shipping a modified GPL program with only an MIT license fails to meet the GPL’s conditions.
4. **When in doubt, describe your use to the rights holder.** For example, “I’d like to modify `report.py` from version 2.0 and ship it in the installer for a paid, closed-source desktop application. Can you license it for that use? Which notices should I include?”

This guide explains how to read common software licenses. For a particular project, check the actual license text for your version, any exceptions and the applicable law. If you’re unsure whether a copied function is a substantial portion or whether an application and library form one work, especially before a commercial release, ask a qualified professional to review the code, how the parts interact and what you plan to ship.
