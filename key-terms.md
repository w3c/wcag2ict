Key terms
---------

WCAG2ICT provides some key glossary terms to address differences between web and non-web contexts and to introduce terms that are nonexistent in WCAG but important to define for a non-web context. “Content” and “user agent” are glossary terms from WCAG 2 that need to be interpreted significantly differently when applied to non-web ICT. The glossary term “web page” in WCAG 2 is replaced with the defined terms “document” and “software”, and both “set of web pages” and “multiple web pages” are replaced with the defined terms “set of documents” and “set of software programs”. The terms introduced by WCAG2ICT are “accessibility services of platform software” because non-web software doesn't leverage the WCAG notion of a user agent, and "closed functionality" which is specific to non-web software. The remaining glossary terms from WCAG 2 are addressed in [Comments on Definitions in WCAG 2 Glossary](#comments-on-definitions-in-wcag-2-glossary). Terms defined and used in WCAG2ICT are applicable only to the interpretation of the guidance in this document. The particular definitions should not be interpreted as having applicability to situations beyond the scope of WCAG2ICT. Further information on usage of these terms follows.

### Accessibility services of platform software

The term **accessibility services of platform software**, as used in WCAG2ICT, has the meaning below:

<DL><DT>accessibility services of platform software (as used in WCAG2ICT)</DT><DD>

services provided by an operating system, [user agent](#user-agent), or other [platform software](#platform-software) that enable [non-web documents](#document) or [non-web software](#software) to expose information about the user interface and events to assistive technologies and accessibility features of software
</DD></DL>
<div class="note">

These services are commonly provided in the form of accessibility APIs (application programming interfaces), and they provide two-way communication with assistive technologies, including exposing information about objects and events.</div>

### Closed functionality

The term **closed functionality**, as used in WCAG2ICT, has the meaning below:

<DL><DT>closed functionality (as used in WCAG2ICT)</DT><DD>

a property or characteristic that prevents users from attaching, installing, or using [assistive technology](#dfn-assistive-technologies)</DD></DL>
<div class="note">

<p>To support users with disabilities, ICT with closed functionality might instead provide built-in features that function as assistive technology or use other mechanisms to make the technology accessible.</p></div>
<div class="example">

Examples of technology that may have closed functionality include but are not limited to: 

* self-service transaction machines or kiosks &mdash; examples include machines used for retail self-checkout, point of sales (POS) terminals, ticketing and self-check-in, and Automated Teller Machines (ATMs).
* telephony devices such as internet phones, feature phones, smartphones, and phone-enabled tablets
* educational devices such as interactive whiteboards and smart boards
* entertainment technologies including gaming platforms or consoles, smart TVs, set-top boxes, smart displays, smart speakers, smart watches, and tablets
* an ebook reader or standalone ebook software that allows assistive technologies to access all of the user interface controls of the ebook program (open functionality) but does not allow the assistive technologies to access the actual content of book (closed functionality).
* medical devices such as digital blood pressure monitors, glucose meters, or other wearable devices
* an operating system that makes the user provide login credentials before it allows any assistive technologies to be loaded. The login portion would be closed functionality.
* other technology devices, such as printers, displays, and Internet of Things (IoT) devices
</div>

<div class="note">
  
Some of these technologies, though closed to some external assistive technologies, often have extensive internal accessibility features that serve as assistive technology that can be used by applications on these devices in the same way assistive technology is used on fully open devices, such as desktop computers. Others are open to some types of assistive technology but not others.</div>

### Content (on and off the web)

WCAG 2 defines **content** as:
>information and sensory experience to be communicated to the user by means of a [user agent](https://www.w3.org/TR/WCAG22/#dfn-user-agents), including code or markup that defines the content's [structure](https://www.w3.org/TR/WCAG22/#dfn-structure), [presentation](https://www.w3.org/TR/WCAG22/#dfn-presentation), and interactions

For non-web content it is necessary to view this a bit more broadly. Within WCAG2ICT, the term “content” is used as follows:

<DL><DT>content (non-web content) (as used in WCAG2ICT)</DT><DD>

information and sensory experience to be communicated to the user by means of **<INS>[[software](#software)]</INS>**, including code or markup that defines the content's [structure](#dfn-structure), [presentation](https://www.w3.org/TR/WCAG22/#dfn-presentation), and interactions
</DD></DL>
<div class="note">

Non-web content occurs in two places; documents and software. When content occurs in a non-web document, a user agent is needed in order to communicate the content's information and sensory experience to the user. When content occurs in non-web software, a separate user agent isn't needed &mdash; the software itself performs that function.</div>
<div class="note">

Content from a third party needs special consideration since sometimes it may be under the control of the author (e.g. contracted and therefore may not be considered 3rd party) and sometimes it is completely out of the control of the author (e.g. email in an email client).</div>
<div class="note">

For non-web software, content also includes the user interface.</div>
<div class="note">

Within WCAG2ICT wherever “content” or “web content” appears in a success criterion it is replaced with “content” using the definition above.</div>


### Menu-driven interface

The term **menu-driven interface**, as used in WCAG2ICT, has the meaning below:

<DL><DT>menu-driven interface (as used in WCAG2ICT)</DT><DD>

an interface composed of menus and sub-menus which the user accesses by pressing buttons or using a touch-screen
</DD></DL>

<div class="example">

Products that have a menu-driven interface include, but are not limited to, self-service transaction machines, printers, and IP-based telephones.</div>

### Non-web document {#document}
The term **non-web document**, as used in WCAG2ICT, has the meaning below:

<DL><DT>non-web document (as used in WCAG2ICT)</DT><DD>

a non-web document that is not a web page, not embedded in web pages nor used in the rendering or functioning of the page. 
</DD></DL>

<div class="note">

All uses of the word "document" by itself within WCAG2ICT mean non-web document.
</div>

<div class="note">

A non-web document is any electronic informational document or media file that is not viewed through a web browser and not considered software itself (i.e. does not have code in it that runs without a player/viewer). Email, email attachments (that are not viewed through a web browser), videos, spreadsheets, txt files, etc. are all examples of non-web documents. Data files that are never meant to be viewed by humans, directly or through a special reader or player, are not considered non-web documents.
</div>

<div class="note">

A document always depends upon a user agent to present its content to the user.
</div>

<div class="note">

For clarity, if a document that is viewable on the web is downloaded from the web and distributed off the web, it becomes a non-web document. 
</div>

<div class="note">

Letters, spreadsheets, emails, books, pictures, presentations, and movies are examples of non-web documents.
</div>

<div class="note">

Software configuration and storage files such as databases and virus definitions, as well as computer instruction files such as source code, batch/script files, and firmware, are examples of files that function as part of software and thus are not examples of documents. If and where software retrieves “information and sensory experience to be communicated to the user” from such files, it is just another part of the content that occurs in software and is covered by WCAG2ICT like any other parts of the software. Where such files contain one or more embedded documents, the embedded documents remain documents under this definition.
</div>

<div class="note">

A collection of files zipped together into an archive, stored within a single virtual hard drive file, or stored in a single "encrypted file system" file, do not constitute a single document.
</div>

<div class="note">

Anything that can present its own content without involving a user agent, such as a self-playing book, is software. It is not a non-web document.
</div>

<div class="note">

A single document may be composed of multiple files such as the video content, closed caption text, etc. This fact is not usually apparent to the end-user consuming the document / content. This is similar to how a single web page can be composed of content from multiple URIs (e.g. the page text, images, the JavaScript, a CSS file etc.).
</div>

<div class="example">
An assembly of files that represented the video, audio, captions, and timing files for a movie would be a non-web document.
</div>

<div class="example">
Counterexample: A binder file used to bind together the various exhibits for a legal case would not be a non-web document.
</div>



### Platform software
The term **platform software**, as used in WCAG2ICT, has the meaning below:
<DL><DT>platform software</DT><DD>software that runs on an underlying software or hardware layer and that provides a set of software services to other software components</DD></DL>
<div class="note">
  
Platform software may run or host other software, and may isolate them from underlying software or hardware layers. </div>
<div class="note">
  
A single software component may have both platform and non-platform aspects.</div>
<div class="example">
  
Examples of platforms are: desktop operating systems; embedded operating systems, including mobile systems; web browsers; plug-ins to web browsers that render a particular media or format; and sets of components that allow other applications to execute, such as applications which support macros or scripting.</div>

This definition is based on the definition of "platform software" found in [ISO_9241-171](https://www.iso.org/standard/39080.html) [[ISO_9241-171]] and [ISO/IEC_13066-1](https://www.iso.org/standard/53770.html) [[ISO/IEC_13066-1]].</DL>

### Set of documents

The term **set of documents**, as used in WCAG2ICT, has the meaning below:

<DL><DT>set of documents (non-web) (as used in WCAG2ICT)</DT><DD>

collection of **<INS>[[documents](#document)]</INS>** that share a common purpose; are created by the same author, group or organization; **<INS>[are published together; and all refer to each other by name or link]</INS>**
</DD></DL>
<div class="note">

Republishing or bundling previously published documents as a collection does not constitute a set of documents.</div>
<div class="note">

If a set is broken apart, the individual parts are no longer part of a set, and would be evaluated as any other individual document is evaluated.</div>

<div class="example">

One example of a set of documents would be a three-part report where each part is a separate file. The table of contents is repeated at the beginning of each file to enable navigation to the other parts.</div>

### Set of software programs

The term **set of software programs**, as used in WCAG2ICT, has the meaning below:

<DL><DT>set of software programs (as used in WCAG2ICT)</DT><DD>

collection of **<INS>[[software](#software) programs]</INS>** that share a common purpose; are created by the same author, group or organization; **<INS>[and are distributed together and can be launched and used independently from each other, but are interlinked each with every other one such that users can navigate from one program to another via a consistent method that appears in each member of the set]</INS>**
</DD></DL>
<div class="note">

Although "sets of web pages" occur frequently, "sets of software programs" appear to be extremely rare.</div>
<div class="note">

Redistributing or bundling previously distributed software as a collection does not constitute a set of software programs.</div>
<div class="note">

Consistent does not mean identical. For example, if a list of choices is provided it might not include the name of the current program.</div>
<div class="note">

If a member of the set is separated from the set, it is no longer part of a set, and would be evaluated as any other individual software program.</div>
<div class="note">

Any software program that is not part of a set, per this definition, would automatically [satisfy any success criterion](#dfn-satisfies) that is specified to apply to “sets of” software (as is true for any success criterion that is scoped to only apply to some other type of content).</div>
<div class="note">

If there is any ambiguity whether the group is a set, then the group is not a set.</div>
<div class="note">

If there is no independent method to launch the software programs (as is common in ICT with closed functionality), those programs would not meet the definition of a “set of software programs”.</div>
<div class="note">

Although the term “software” is used throughout this document because this would apply to stand-alone software programs as well as individual software components and the software components in software-hardware combinations, the concept of “set of software programs” would only apply (by definition) to programs that can be launched separately from each other. Therefore, in the WCAG2ICT guidance for the provisions that use the phrase “set of” (success criteria 2.4.1, 2.4.5, 3.2.3, 3.2.4, and 3.2.6), the phrase “set of software programs” is used.</div>
<div class="example">

One example of a set of software programs would be a group of programs that can be launched and used separately but are distributed together and all have a menu that allows users to launch, or switch to, each of the other programs in the group.

Counterexamples: Examples of things that are **not** sets of software programs:

* A suite of programs for authoring different types of documents (text, spreadsheets, presentations, etc.) where the programs don't provide an explicit, consistent means to launch, or switch to, each of the other programs in the group.
* An office package consisting of multiple programs that launches as a single program that provides multiple functionalities such as writing, spreadsheet, etc., but the only way to navigate between programs is to open a document in one of the programs.
* A bundle of software programs that is sold together but the only way to navigate between the programs in the bundle is to use a platform software level menu to navigate between them (and not via a menu provided by each program that allows you to navigate to just the other programs in this bundle).
* A group of programs that was a set, but the programs have been moved to separate locations so that their “set” behaviors were disrupted and no longer work. Even though they _were_ a set at one time, because they are no longer installed as a set they no longer _are_ a set and would not need to meet any success criteria that apply to sets of software.</div>

### Software

The term **software** as used in WCAG2ICT, has the meaning below:

<DL><DT>software (as used in WCAG2ICT)</DT><DD>

software products, or software aspects of hardware-software products, that have a user interface and do not depend upon a separate [user agent](#user-agent) to present any of its [content](#content-on-and-off-the-web)
</DD></DL>
<div class="note">

For software, the user interface and any other embedded content is covered by these guidelines. The software provides a function equivalent to a user agent for the embedded content.</div>
<div class="note">

Software without a user interface does not have content and is not covered by these guidelines. For example, driver software with no user interface would not be covered.</div>
<div class="note">

Because software with a user interface provides a function equivalent to a user agent in addition to content, the application of some WCAG 2 success criteria would be different for content embedded in software versus content in a document, where it is viewed through a separate user agent (e.g. browser, player, viewer, etc.).</div>

### User agent

WCAG 2 defines **user agent** as:

<blockquote>
any software that retrieves and presents web content for users

<div class="example">

Web browsers, media players, plug-ins, and other programs — including <a href="https://www.w3.org/TR/WCAG22/#dfn-assistive-technologies">assistive technologies</a> — that help in retrieving, rendering, and interacting with web content.</div>
</blockquote>

For non-web ICT, “user agent” needs to be viewed differently. In WCAG 2, the term “user agent” only refers to retrieval and display of web content. For non-web ICT, the term “user agent” refers to retrieval and display of separate content that is _not on the web_, which WCAG2ICT refers to as a “document”. Within WCAG2ICT, the term “user agent” is used as follows:

<DL><DT>user agent (as used in WCAG2ICT)</DT><DD>

any [software](#software) that retrieves and presents **<INS>[documents]</INS>** for users
</DD></DL>
<div class="note">

Software that only displays the [content](#content-on-and-off-the-web) contained within it is not considered to be a user agent. It is just considered to be software.</div>
<div class="note">

An example of software that is not a user agent is a calculator application that doesn't retrieve the calculations from outside the software to present it to a user. In this case, the calculator software is not a user agent, it is simply software with a user interface.</div>
<div class="note">

Software that only shows a preview of content, such as a thumbnail or other non-fully functioning presentation, is not providing full user agent functionality.</div>

### Virtual keyboard

The term **virtual keyboard**, as used in WCAG2ICT, has the meaning below:

<DL><DT>virtual keyboard (as used in WCAG2ICT)</DT><DD>

any software that acts as a keyboard and generates output that is treated by other software as keystrokes from a keyboard
</DD></DL>
<div class="note">

Eye-gaze, morse code, speech, and switches (e.g. sip-and-puff) have all been used by virtual keyboards as input that generates "keystroke" output.</div>
