## Introduction

### Background

This document is an update to a W3C [Working Group Note](https://www.w3.org/policies/process/#note-track) to incorporate new guidelines, success criteria, and definitions added in WCAG 2.1 and 2.2. The current version also includes Level AAA success criteria.

[Guidance on Applying WCAG 2.0 to Non-Web Information and Communications Technologies (WCAG2ICT)](https://www.w3.org/TR/2013/NOTE-wcag2ict-20130905/), approved in September 2013, described how WCAG 2.0 could be applied to non-web documents and non-web software.  WCAG2ICT was organized to mirror WCAG’s sections: Perceivable, Operable, Understandable, and Robust.  WCAG2ICT clarified when and how WCAG success criteria could be applied to non-web documents and non-web software.  Some were applicable without modification and some were applicable with edits and/or notes.  Glossary terms were also reviewed.  Level AAA success criteria were not addressed in the 2013 WCAG2ICT Working Group Note. 

The 2013 version of WCAG2ICT has been relied upon in standards, regulations, and legislation.  An example is [ETSI EN 301 549 version 3.2.1](http://www.etsi.org/deliver/etsi_en/301500_301599/301549/03.02.01_60/en_301549v030201p.pdf) \[\[etsi-en-301-549\]\] (Europe) as well as other standards that reference or incorporate EN 301 549 (e.g., India, Kenya, Australia).  Another example is the U.S. [Standards for Section 508 of the Rehabilitation Act](https://www.ecfr.gov/current/title-36/part-1194) and its [Application of WCAG 2.0 to Non-Web ICT](https://www.federalregister.gov/documents/2017/01/18/2017-00395/information-and-communication-technology-ict-standards-and-guidelines#h-36), where WCAG was incorporated by reference into Section 508 as the [accessibility standard applicable to non-web documents](https://www.access-board.gov/ict/#E205.4), which also requires [WCAG conformance for non-web software](https://www.access-board.gov/ict/#E207.2).

These standards and regulations look to WCAG2ICT for detailed direction and guidance on how to apply WCAG to non-web technology.  WCAG2ICT also resulted in a few exceptions where specific success criteria are not required in non-web contexts.

### Guidance in this document

WCAG2ICT provides informative guidance (guidance that is not [normative](https://www.w3.org/TR/WCAG22/#dfn-normative) and does not set requirements) with regard to the interpretation and application of Web Content Accessibility Guidelines (WCAG) to non-web information and communications technologies (ICT).  WCAG2ICT is a [Working Group Note](https://www.w3.org/policies/process/#WGNote) (in contrast to WCAG 2.0, WCAG 2.1, and WCAG 2.2, which are W3C [Recommendations](https://www.w3.org/policies/process/#RecsW3C)).  WCAG2ICT provides informative guidance on applying WCAG 2.0, 2.1, and 2.2 levels A, AA, and AAA success criteria to non-web ICT, including non-web documents and non-web software.
<div class="note">

The use of “WCAG 2” means all WCAG 2.x versions &mdash; 2.0, 2.1, and 2.2.</div>

WCAG2ICT is intended to help clarify how to use WCAG 2 to make non-web documents and non-web software more accessible to people with disabilities.  Addressing accessibility involves addressing the needs of people with auditory, cognitive, neurological, physical, speech, and visual impairments, as well as the accessibility needs of people caused by the effects of aging.  Although WCAG 2 addresses some user needs for people with cognitive and learning disabilities (as well as those with mental health-related disabilities), following the WCAG supplement [Making Content Usable for People with Cognitive and Learning Disabilities](https://www.w3.org/TR/coga-usable/) is recommended for non-web ICT in order to address the user needs of these groups.  Developers are also encouraged to obtain testing input from people with disabilities who use their applications and content.

Although WCAG2ICT covers a wide range of issues, it is not able to address all the needs of all people with disabilities.  Since WCAG 2 was developed for the web, addressing accessibility for non-web documents and non-web software may involve requirements and considerations beyond those included in this document.  Authors and developers are encouraged to seek relevant advice about current best practices to ensure that non-web documents and non-web software are as accessible as possible to people with disabilities.  The following supporting documents contain helpful information for learning about the user needs, intent, and generalized implementation techniques to support a wider range of people with disabilities:

* [WCAG 2 Overview](https://www.w3.org/WAI/standards-guidelines/wcag/)
* [Techniques for WCAG 2.2](https://www.w3.org/WAI/WCAG22/Techniques/) \[\[WCAG22-TECHS\]\]
* [How to Meet WCAG (Quick Reference)](https://www.w3.org/WAI/WCAG22/quickref/)
* [Additional Accessibility Guidelines Working Group Publications](https://www.w3.org/groups/wg/ag/publications/)
  
While WCAG 2 was designed to be technology neutral, it assumes the presence of a “user agent” such as a browser, media player, or assistive technology that is used as a means to access web content.  As a result, the application of WCAG 2 to documents and software in non-web contexts necessitates some interpretation in order to determine how the intent of each WCAG 2 success criterion could be met in these different contexts of use.  Therefore, the bulk of the WCAG2ICT Task Force’s work involved evaluating how each WCAG 2 success criterion would apply in the context of non-web ICT.

The WCAG2ICT Task Force found that the majority of WCAG 2 success criteria can be applied to non-web documents and non-web software with either no or minimal changes.  Since most of the success criteria do not include any web-related terms, they apply directly as written and as described in the “Intent” sections from the [Understanding WCAG 2.2](https://www.w3.org/WAI/WCAG22/Understanding/) \[\[UNDERSTANDING-WCAG22\]\] resource.  Additional notes were provided, as needed, to increase understanding about applying WCAG success criteria to non-web documents and non-web software.  However, because it is not possible to satisfy all Level AAA success criteria for some non-web content, it is not recommended that Level AAA conformance be required as a general policy for non-web documents and non-web software.

#### Interpretation of web terminology in a non-web context

When certain web-specific terms or phrases like “web page(s)” were used in success criteria, those were replaced with non-web terms or phrases like “non-web document(s) and non-web software”.  Additional notes were also provided to explain the terminology replacements.

<div class="note">

WCAG2ICT’s guidance for [documents](#document) is technically scoped to [non-web documents](#non-web-document) (in other words, those distributed outside of websites).

</div>

A small number of success criteria are written to apply to “a set of web pages” or “multiple web pages” and depend upon all pages in the set to share some characteristic or behavior.  Since the unit of conformance in WCAG 2 is a single web page, the Working Group determined that the equivalent unit of conformance for non-web documents is a single document.  It follows that an equivalent unit of evaluation for a “set of web pages” would be a “[set of documents](#set-of-documents)”.  Since it is not possible to unambiguously carve up non-web software into discrete pieces, a single “web page” was equated to a “software program” and a “set of web pages” was equated to a “[set of software programs](#set-of-software-programs)”.  Both of these terms are defined in the [Key terms](#key-terms) section of this document.

<div class="note">

Sets of non-web software that meet this definition appear to be extremely rare.</div>

Not all WCAG success criteria have been fully adopted in all local standards, regulations, and legislation, and some may not apply to all technologies.  Some standards and regulations have used the guidance in WCAG2ICT to determine whether or not certain success criteria apply to non-web documents and non-web software. 

For example, Section 508 (U.S.) and EN 301 549 Versions 3.2.1 and earlier do not apply these four success criteria to non-web documents and non-web software: 2.4.1 Bypass Blocks, 2.4.5 Multiple Ways, 3.2.3 Consistent Navigation, and 3.2.4 Consistent Identification. EN 301 549 v.3.2.1 also does not apply these two success criteria to non-web software: 2.4.2 Page Titled and 3.1.2 Language of Parts. 

EN 301 549 4.1.1 does not apply 2.4.1 Bypass Blocks and 2.4.5 Multiple Ways. However, it now does apply 3.2.3 Consistent Navigation to non-web documentation and applies 3.2.4 Consistent Identification to both non-web documents and non-web software. EN 301 549 v4.1.1 also does not apply 3.1.2 Language of Parts to non-web software.

In contrast, the U.S. Department of Justice [Guidance to Revisions to ADA Title II Regulation on Accessibility of Web Information and Services of State and Local Government Entities, Appendix D to Part 35, Title 28](https://www.ecfr.gov/current/title-28/chapter-I/part-35/appendix-Appendix%20D%20to%20Part%2035) directs implementers to use the guidance in WCAG2ICT to determine which WCAG success criteria apply and, where they do, how to apply the requirements to mobile applications. WCAG2ICT provides guidance to inform these decisions but does not specifically identify which success criteria can or should apply to non-web documents and non-web software. It is up to implementers to consider whether individual success criteria apply.

The glossary terms in WCAG 2 were also reviewed. Most were applied as written to non-web documents and non-web software. Some required additional notes or edits (largely related to phrases like “web page(s)”). This version of the WCAG2ICT Note also includes a few terms used only in Level AAA success criteria that previous versions did not address.

### Excluded from scope

The following are out of scope for WCAG2ICT:

* WCAG2ICT does not seek to determine which WCAG 2 provisions (principles, guidelines, or success criteria) should or should not apply to non-web documents and non-web software, but rather &mdash; if applied &mdash; _how_ they would apply.
* WCAG2ICT does not propose changes to WCAG 2 or its supporting documents.  However, during the development of this document, the WCAG2ICT Task Force did seek clarification on the intent of a number of the success criteria, which led to clarifications in the Understanding WCAG 2 document.
* WCAG2ICT does not include interpretations for implementing WCAG 2 in web technologies. 
* WCAG2ICT is not sufficient by itself to ensure accessibility in non-web documents and non-web software.  This is because WCAG2ICT does not address accessibility requirements beyond those covered by WCAG, which, as a web standard, does not fully cover all accessibility requirements for:
  - non-user interface aspects of platforms, 
  - user-interface components as individual items, or 
  - ICT with closed functionality (where there is no assistive technology to communicate programmatic information).
* WCAG2ICT does not comment on hardware aspects of products because the basic constructs on which WCAG 2 is built do not apply to hardware.
* WCAG2ICT does not provide supporting techniques for implementing WCAG 2 in non-web documents and non-web software.
* WCAG2ICT is purely an informative Note about non-web ICT.  
* WCAG2ICT is not a standard and does not describe how non-web ICT should conform to it or to WCAG 2.

### Document overview

WCAG2ICT includes text excerpted from the WCAG 2.2 principles, guidelines, success criteria, and glossary definitions without any changes.  The guidance provided by WCAG2ICT for each principle, guideline, success criterion, and definition is preceded by a heading beginning with “Applying…”.  This guidance was created and updated by the WCAG2ICT Task Force, then reviewed and approved by the Accessibility Guidelines Working Group.

### Document conventions

The following stylistic conventions are used in WCAG2ICT:

* Quotes from WCAG 2 are in `<blockquote>` elements and visually styled with a gray bar on the left, and immediately follow the heading for the principle, guideline, or success criterion.
* Additional guidance provided by WCAG2ICT begins with the phrase “Applying” and has no special visual styling.
* Replacement text that is presented to show how a success criterion would read as modified by the advice in WCAG2ICT is in `<ins>` elements that are visually styled as green text with a dotted underline.
* Links that are contained in the word replacement text are also styled with bold text.
* Notes are slightly inset and begin with the phrase “NOTE” &mdash; each note is in its own inset box that is styled in pale green with a darker green line on the left side of the box.
* Where WCAG Notes have been replaced or significantly rewritten in the guidance, they are notated with ”(REPLACED)”; and where WCAG2ICT added new notes, they are notated with “(ADDED)”.
* References to glossary items from WCAG 2 are presented in `<cite>` elements that are visually styled as ordinary text with a dotted underline, and contain title attributes noting these are WCAG definitions &mdash; they turn blue with a yellow background when mouse or keyboard focus is placed over them.
* References to glossary items in WCAG2ICT are presented in `<cite>` elements that are visually styled as ordinary text with a dark gray underline.
* In headings, the term ”Success Criterion” has been shortened to “SC” for brevity.
* The short title “WCAG2ICT” is used to reference this document.

### Comparison with the December 2025 WCAG2ICT Note

The following changes and additions have been made to update the December 2025 WCAG2ICT document to incorporate guidance on the Level AAA success criteria.

- Added guidance for WCAG 2.1 and 2.2 Level AAA success criteria:
  - [1.2.6 Sign Language (Prerecorded)](#sign-language-prerecorded)
  - [1.2.7 Extended Audio Description (Prerecorded)](#extended-audio-description-prerecorded)
  - [1.2.8 Media Alternative (Prerecorded)](#media-alternative-prerecorded)
  - [1.2.9 Audio-only (Live)](#audio-only-live)
  - [1.3.6 Identify Purpose](#identify-purpose)
  - [1.4.6 Contrast (Enhanced)](#contrast-enhanced)
  - [1.4.7 Low or No Background Audio](#low-or-no-background-audio)
  - [1.4.8 Visual Presentation](#visual-presentation)
  - [1.4.9 Images of Text (No Exception)](#images-of-text-no-exception)
  - [2.1.3 Keyboard (No Exception)](#keyboard-no-exception)
  - [2.2.3 No Timing](#no-timing)
  - [2.2.4 Interruptions](#interruptions)
  - [2.2.5 Re-authenticating](#re-authenticating)
  - [2.2.6 Timeouts](#timeouts)
  - [2.3.2 Three Flashes](#three-flashes)
  - [2.3.3 Animation from Interactions](#animation-from-interactions)
  - [2.4.8 Location](#location)
  - [2.4.9 Link Purpose (Link Only)](#link-purpose-link-only)
  - [2.4.10 Section Headings](#section-headings)
  - [2.4.12 Focus Not Obscured (Enhanced)](#focus-not-obscured-enhanced)
  - [2.4.13 Focus Appearance](#focus-appearance)
  - [2.5.5 Target Size (Enhanced)](#target-size-enhanced)
  - [2.5.6 Concurrent Input Mechanisms](#concurrent-input-mechanisms)
  - [3.1.3 Unusual Words](#unusual-words)
  - [3.1.4 Abbreviations](#abbreviations)
  - [3.1.5 Reading Level](#reading-level)
  - [3.1.6 Pronunciation](#pronunciation)
  - [3.2.5 Change on Request](#change-on-request)
  - [3.3.5 Help](#help)
  - [3.3.6 Error Prevention (All)](#error-prevention-all)
  - [3.3.9 Accessible Authentication (Enhanced)](#accessible-authentication-enhanced)
- Structural change to accommodate Level AAA content in a separate section: [Comments on Level AAA success criteria](#comments-on-level-aaa-success-criteria)
- Structural change to [Success criteria problematic for closed functionality](#success-criteria-problematic-for-closed-functionality) to accommodate Level AAA content in a separate section: [Level AAA criteria](#level-aaa-criteria)
- Minor editorial changes to improve readability including:
  - Change from "non-web documents and software" to "non-web documents and non-web software" 
  - Consistent use of "non-web document" to reduce confusion (in place of "document" and "non-web document") 
  - Clarification that contrast only applies to emissive displays ([1.4.3 Contrast (Minimum)](#contrast-minimum), [1.4.6 Contrast (Enhanced)](#contrast-enhanced))
  - Updated guidance for [2.1.1 Keyboard](#keyboard) in [Success criteria problematic for closed functionality](#success-criteria-problematic-for-closed-functionality)
  - Updated word substitution (removal of "web page") in [3.2.6 Consistent Help](#consistent-help) and [3.3.8 Accessible Authentication (Minimum)](#accessible-authentication-minimum)


### Comparison with the 2013 WCAG2ICT Note

The following changes and additions have been made to update the 2013 WCAG2ICT document to incorporate the [new features in WCAG 2.1](https://www.w3.org/TR/WCAG21/#new-features-in-wcag-2-1), the [new features in WCAG 2.2](https://www.w3.org/TR/WCAG22/#new-features-in-wcag-2-2) (inclusive of the change to 4.1.1 Parsing, as described in the [Comparison with WCAG 2.1](https://www.w3.org/TR/WCAG22/#comparison-with-wcag-2-1)), and the addition of Level AAA success criteria.
<div class="note">
<ul>
<li>All of the existing sections from 2013 have undergone close review by the WCAG2ICT Task Force and been approved by the Accessibility Guidelines Working Group.</li>
<li>Many sections needed only minor editorial and link URL updates, such as the guidance for the original success criteria of WCAG 2.0.</li>
</ul>
</div>

* New [Background](#background) section describing the history and known uses of WCAG2ICT.
* New key terms introduced by WCAG2ICT:
  - [closed functionality](#closed-functionality)
  - [menu-driven interface](#menu-driven-interface)
  - [platform software](#platform-software)
  - [virtual keyboard](#virtual-keyboard)
* New WCAG 2.1 success criteria and guidelines:
  - [Success Criterion 1.3.4 Orientation](#orientation)
  - [Success Criterion 1.3.5 Identify Input Purpose](#identify-input-purpose)
  - [Success Criterion 1.4.10 Reflow](#reflow)
  - [Success Criterion 1.4.11 Non-text Contrast](#non-text-contrast)
  - [Success Criterion 1.4.12 Text Spacing](#text-spacing)
  - [Success Criterion 1.4.13 Content on Hover or Focus](#content-on-hover-or-focus)
  - [Success Criterion 2.1.4 Character Key Shortcuts](#character-key-shortcuts)
  - [Guideline 2.5 Input Modalities](#input-modalities)
  - [Success Criterion 2.5.1 Pointer Gestures](#pointer-gestures)
  - [Success Criterion 2.5.2 Pointer Cancellation](#pointer-cancellation)
  - [Success Criterion 2.5.3 Label in Name](#label-in-name)
  - [Success Criterion 2.5.4 Motion Actuation](#motion-actuation)
  - [Success Criterion 4.1.3 Status Messages](#status-messages)
* New WCAG 2.2 success criteria:
  - [Success Criterion 2.4.11 Focus Not Obscured (Minimum)](#focus-not-obscured-minimum)
  - [Success Criterion 2.5.7 Dragging Movements](#dragging-movements)
  - [Success Criterion 2.5.8 Target Size (Minimum)](#target-size-minimum)
  - [Success Criterion 3.2.6 Consistent Help](#consistent-help)
  - [Success Criterion 3.3.7 Redundant Entry](#redundant-entry)
  - [Success Criterion 3.3.8 Accessible Authentication (Minimum)](#accessible-authentication-minimum)
* WCAG 2.1 and 2.2 Level AAA success criteria:
  - [1.2.6 Sign Language (Prerecorded)](#sign-language-prerecorded)
  - [1.2.7 Extended Audio Description (Prerecorded)](#extended-audio-description-prerecorded)
  - [1.2.8 Media Alternative (Prerecorded)](#media-alternative-prerecorded)
  - [1.2.9 Audio-only (Live)](#audio-only-live)
  - [1.3.6 Identify Purpose](#identify-purpose)
  - [1.4.6 Contrast (Enhanced)](#contrast-enhanced)
  - [1.4.7 Low or No Background Audio](#low-or-no-background-audio)
  - [1.4.8 Visual Presentation](#visual-presentation)
  - [1.4.9 Images of Text (No Exception)](#images-of-text-no-exception)
  - [2.1.3 Keyboard (No Exception)](#keyboard-no-exception)
  - [2.2.3 No Timing](#no-timing)
  - [2.2.4 Interruptions](#interruptions)
  - [2.2.5 Re-authenticating](#re-authenticating)
  - [2.2.6 Timeouts](#timeouts)
  - [2.3.2 Three Flashes](#three-flashes)
  - [2.3.3 Animation from Interactions](#animation-from-interactions)
  - [2.4.8 Location](#location)
  - [2.4.9 Link Purpose (Link Only)](#link-purpose-link-only)
  - [2.4.10 Section Headings](#section-headings)
  - [2.4.12 Focus Not Obscured (Enhanced)](#focus-not-obscured-enhanced)
  - [2.4.13 Focus Appearance](#focus-appearance)
  - [2.5.5 Target Size (Enhanced)](#target-size-enhanced)
  - [2.5.6 Concurrent Input Mechanisms](#concurrent-input-mechanisms)
  - [3.1.3 Unusual Words](#unusual-words)
  - [3.1.4 Abbreviations](#abbreviations)
  - [3.1.5 Reading Level](#reading-level)
  - [3.1.6 Pronunciation](#pronunciation)
  - [3.2.5 Change on Request](#change-on-request)
  - [3.3.5 Help](#help)
  - [3.3.6 Error Prevention (All)](#error-prevention-all)
  - [3.3.9 Accessible Authentication (Enhanced)](#accessible-authentication-enhanced)
* Obsolete and removed WCAG 2.2 success criteria (and for which errata exist for WCAG 2.0 and 2.1):
  - [Success Criterion 4.1.1 Parsing](#parsing22)
* New terms from WCAG 2.1 and 2.2:
  - added to [Glossary items that apply to all technologies](#glossary-items-that-apply-to-all-technologies): 
    * dragging movements, focus indicator, minimum bounding box, motion animation, perimeter, pointer input, process, region, single pointer, state, status message, and user inactivity
  - added to [Glossary items with specific guidance](#glossary-items-with-specific-guidance): 
    * [cognitive function test](#dfn-cognitive-function-test)
    * [css pixel](#dfn-css-pixels)
    * [down event](#dfn-down-event)
    * [keyboard shortcut](#dfn-keyboard-shortcuts)
    * [style property](#dfn-style-properties)
    * [target](#dfn-targets)
    * [up event](#dfn-up-event)
* Updated terms:
  - [large scale](#dfn-large-scale)
  - [set of web pages](#dfn-set-of-web-pages)
  - [set of non-web documents](#set-of-documents)
  - [set of software programs](#set-of-software-programs)


