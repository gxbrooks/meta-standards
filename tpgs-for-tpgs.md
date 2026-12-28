---

## title: Technical Policies and Guidelines for Technical Policies and Guidelines

# Technical Policies and Guidelines for Technical Standards and Guidelines

Technical Policies and Guidelines (TPGs) are documents that provide directions to a community of technical users in some technical area on what standards statements the users must comply with and what guidance statements the users should comply with as a best practice, but may choose not to if there is a good reason. This Technical Standards and Guidelines TPG (TPG2) is a meta-standard (i.e. a standard on standards) on how to author and publish TPGs.

## Purpose

The purpose of the TPG2 is to provide a Word template to authors of technical standards for better consistency and content.

## Definitions

A *Topic is* topical content (and in our case web content) organized around a single topic of digestible size. Topics are the way to organize web content. Wikipedia is the quintessential example of topical web content and the third most popular content website.

A standard topic consists of a document prologue and six subsections:


| Subsection     | Description                                                                                                                                                                                                  |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Topic Prologue | The topic prologue is the narrative content between the H1 title of a TPG and the first H2 subsection (i.e. the Purpose).                                                                                    |
| Purpose        | The Purpose section provides the rationale for having the standard, explains the use of the standard, and describes the audiences for which the standard is intended.                                                  |
| Definitions    | The Definitions section defines all terms used in the statements section and gives an overview of the concepts and context a reader needs to follow the statements. The Definitions section is written as a narrative in logical order, grouped by product where terms belong to a product, and illustrated with diagrams or pictures. Defining a term before referring to the term is a best practice, and this template encourages that best practice. |
| Roles          | The Roles (and Responsibilities) section should define all the major actors (as actors in an [object-oriented design model](https://www.wikiwand.com/en/Object-oriented_design)) and the responsibilities of those actors. |
| Statements     | The statements section contains all the statements that constitute the standard and best practices. Each statement is short and to the point; rationale belongs in the Commentary.                          |
| Commentary     | The Commentary section explains selected statements in narrative form: what the practice is, where the practice applies, why the practice exists (with the pros and cons of the practice), and how to apply the practice. The Commentary section is not a changelog or a record of how statement wording evolved. Reserve product-specific procedures for implementation guides or runbooks unless the standard itself is product-scoped. |
| References     | The References section provides links to other relevant content inside or outside the standard.                                                                                                               |


## Roles and Responsibilities

The *Standard Author* is the architect or subject matter expert that authors a standard. The standard author is responsible for following the standards and guidelines in the TPG2.

The *Publisher* is the person that publishes content. In many cases the publisher and the standard author are the same person, but not necessarily. The publisher is knowledgeable about the myPepsiCo.com portal. The publisher creates content pages, configures the pages, and populates the pages with web content. If the standard author used this template, then publishing is pretty much a cut and paste activity.

## Statements

- **1. Word Template Usage**
  - **1.1** A TPG ***may*** contain one or more standard topics.
  - **1.2** Each topic ***must*** contain a title and six specific subsections.
  - **1.3** The title ***must*** be a “Heading 1” section header.
  - **1.4** The subsections ***must*** be “Heading 2” section headers
  - **1.5** The “Heading 2” subsection titles ***must*** be Purpose, Definitions, Roles & Responsibilities, Statements, Commentary, and References in that order.
  - **1.6** Subsections ***may*** contain “Heading 3” or higher subsection in to organize content in any of the six major subsections, with the exception of the Statements subsection.
  - **1.7** The Definitions, Commentary, and References sections ***may*** be empty.
  - **1.8** The Statements section ***must*** be a block of hierarchical Word list as shown in this Statements section.
- **2. Content Authoring**
  - **2.1** Each statement in the standard ***must*** have a unique outline number (within the standard) assigned to the statement.
  - **2.2** Content authors ***must*** not use passive voice, especially in a statement.
  - **2.3** Content authors ***must*** use the key words for authoring standards as defined in [Key Words for Authoring Technical Standards](https://pepsico.sharepoint.com/:w:/r/teams/ServiceProductsArchitecture/Shared%20Documents/General/Meta%20Standards/Key%20Words%20for%20Authoring%20Technical%20Standards.docx?d=wbd410cc52c3a41e3b1479d4210564edc&csf=1&web=1&e=efep6e). These key words include:
    - **2.3.1** “May” and “optional” for allowed variations which are not best or worst practices.
    - **2.3.2** “Should” and “recommended” for best practices.
    - **2.3.3** “Should not” and “not recommended” for worst practices.
    - **2.3.4** “Must,” “required,” “shall,” “must not,” and “shall not” for mandatory practices.
  - **2.4** Each statement ***should*** be short and to the point: one requirement, with the rationale left to the Commentary.
  - **2.5** A statement ***should*** name the role that must or should act, as defined in the Roles and Responsibilities section, unless the statement applies to everyone. The same practice applies to statements about anti-patterns.
  - **2.6** Where a standard has numbered section headers, each statement number ***must*** extend the number of the section that contains the statement.
    - **2.6.1** Authors ***must not*** number statements in a separate sequence that runs parallel to the section numbers.
    - **2.6.2** Authors ***may*** leave section headers unnumbered, in which case statements ***must*** carry a separate numbering.
  - **2.7** Authors ***should*** nest a statement that qualifies another statement under that other statement, rather than placing the two statements side by side.
    - **2.7.1** Authors ***must*** nest a statement that states an exception to, or a restriction on, another statement under that statement.
    - **2.7.2** A nested statement ***must not*** contradict the parent statement; the nested statement ***must*** narrow, except or detail the parent statement.
    - **2.7.3** Authors ***should not*** nest statements more than two levels below the section that contains the statements.
  - **2.8** Authors ***must*** refer to a statement as “Statement *n.n*” and to a commentary subsection as “Commentary *n.n*”, using the numbering of the standard. See the commentary on Statement 2.8.
    - **2.8.1** Authors ***must not*** type a number that the document format can derive.
    - **2.8.2** Authors ***may*** write a span of consecutive statements as “Statements *n.n* to *n.n*”.
  - **2.9** Authors ***must not*** use a pronoun in place of the noun that the pronoun refers to.
    - **2.9.1** Authors ***may*** use a pronoun when the noun is a short distance before the pronoun, and no other noun nearby makes the reference ambiguous or confusing.
- **3. Definitions**
  - **3.1** The Definitions section ***must*** be written in narrative form. The Definitions section ***must not*** be a table of terms.
  - **3.2** The term being defined ***must*** be in italics where the term is defined.
  - **3.3** Terms that belong to one product ***should*** be grouped under a subsection for that product. Terms that belong to no product (for example, industry terms) ***should*** go in the main Definitions section or in another subsection named for the topic.
  - **3.4** The Definitions section ***should*** give an overview of the concepts and context behind the terms, not only the definitions of the terms.
  - **3.5** The Definitions section ***should*** read as a story in logical order: each term ***should*** build on terms already introduced.
  - **3.6** The Definitions section ***should*** include diagrams or pictures that illustrate the terms and concepts, and the relations between the terms and concepts.
- **4. Commentary**
  - **4.1** A commentary subsection ***should*** relate to specific statements and ***should*** name the statements as “Statement n.n”, not as sections.
  - **4.2** A commentary subsection ***should*** be written in narrative form. A commentary subsection ***should not*** label parts of the subsection “What”, “Where”, “Why” and “How”.
  - **4.3** The first paragraph of a commentary subsection ***must*** say what the practice is. A description of where the practice applies ***may*** qualify that first paragraph.
  - **4.4** A commentary subsection ***must*** explain why the practice exists. The explanation ***should*** include the pros and cons of the practice and of any alternatives to the practice.
  - **4.5** A commentary subsection ***may*** explain how to apply the practice, with examples, procedures, or configuration snippets.

## Commentary

### Narrative definitions (Statements 3.1 to 3.6)

A table of terms forces every definition into a cell and every term into alphabetical or arbitrary order, so the reader gets isolated fragments and no picture of how the concepts fit together. A narrative introduces the terms in the order the reader needs, as part of an explanation of the domain, so that by the end of the Definitions section the reader understands the model that the statements constrain. Italicizing each term where the term is defined lets the reader still scan for a term.

Grouping by product tells the reader whose vocabulary a term belongs to. The grouping matters when two products use the same word for different things, or different words for the same thing. Industry terms that no product owns stay in the main section, or in a topic subsection such as “Messaging” or “Kubernetes”, ahead of the product terms that build on the industry terms.

A diagram often defines a set of related terms better than any amount of prose, because a diagram shows the relationships between the terms. The cost is upkeep: a diagram has to change when the model does, so keep the source of the diagram beside the document.

### Short statements that name roles (Statements 2.4 and 2.5)

Readers come back to the Statements section to check what the readers must do, so a statement should be quick to read and unambiguous. Rationale, examples and exceptions make a statement long and hide the key word, so rationale, examples and exceptions belong in the Commentary. Naming the role makes clear who is accountable; a statement such as “Hosts must not carry application tags” leaves unclear whether the platform engineer who sets the tag, or the administrator who copies the tag into another system, should act. Statements that apply to everyone, such as one forbidding passive voice, need no role.

### Numbering statements with their sections (Statement 2.6)

A reader who is looking at section 4.3 and finds a statement numbered 3.2 has to remember two numbering schemes and work out which scheme a cross-reference meant. Two parallel sequences also drift: inserting a section renumbers the headings and leaves the statements behind, so “Statement 3.2” and “section 4.3” slowly stop corresponding to anything. Extending the section number removes the second scheme. Statement 4.3.2 is the second statement of section 4.3, and the number stays correct as long as the section number does.

The cost is renumbering. Moving a statement between sections changes the number of the statement, and every reference to the statement. The cost is real, and is the reason to decide early whether section headers carry numbers at all: a standard with unnumbered headings keeps a single statement sequence that survives reorganization. What a standard must not do is run both schemes at once.

Where the document format can derive the numbers (AsciiDoc section numbering, a Word multilevel list bound to the heading styles), prefer derived numbers over typed numbers, so that section numbers and statement numbers cannot drift apart.

### Nesting qualifications and exceptions (Statement 2.7)

Statements that qualify each other read badly as a flat list. A rule and an exception to the rule look like two independent requirements of equal weight, and a reader who stops at the rule gets the wrong answer. Nesting shows the relationship in the structure: the parent is the rule, the children are the cases that narrow the rule, and reading the parent alone is never actively misleading.

Nesting also helps the writer. If a statement cannot be expressed as a narrowing of the parent statement, the statement is usually a different rule that belongs elsewhere, and nesting makes the misfit obvious. The limit of two levels below the section exists because deeper nesting stops being readable as a rule and starts being a decision tree, which belongs in the Commentary.

A nested statement must still be a complete statement, with a key word and a role. “Except on Windows” is not a statement; “Platform engineers *may* omit the agent tag on Windows hosts” is.

### Naming what a cross-reference points at (Statement 2.8)

A bare number tells the reader nothing about the target of a cross-reference. “See 5.3.1” could be a statement, a commentary subsection, a figure or a section of prose, and the reader has to follow the link to find out or, more often, does not follow the link. Naming the kind of target in the reference (“Statement 4.3.1”, “Commentary 5.3.1”) lets a reader decide whether the detour is worth taking, and makes the statement and the explanation of the statement visibly two different things.

Statement 2.8.1 keeps the numbers honest. A number typed into the reference text is a copy, and copies drift: insert a statement and every typed number after the new statement is wrong, silently, because nothing validates prose. Where the format can derive the number, as with AsciiDoc cross-references to numbered sections or a Word cross-reference field, let the format derive the number. Type the number only where the target is not a numbered element the format knows about, and then expect to maintain the typed number.

Markdown is a format that cannot derive outline numbers. A nested Markdown list restarts at 1 on every level, and some renderers show the nested levels as roman numerals and letters. The statements in this standard therefore carry typed numbers, and an author who inserts a statement renumbers the statements that follow and corrects the references to those statements.

Statements and commentary subsections usually need different mechanisms, which is worth knowing before adopting Statement 2.8. A commentary subsection is a section, so the format numbers the subsection, and a plain cross-reference can render both the word “Commentary” and the number. A statement is usually a list item or a paragraph, which many formats do not number, so the reference text carries the number and the author maintains the number. The difference is a reason to keep statement numbers stable (Statement 2.6) rather than a reason to avoid referring to statements.

### Nouns instead of pronouns (Statement 2.9)

A standard repeats the noun instead of replacing the noun with a pronoun such as “it”, “they”, “this” or “that”. The practice applies to all text in a standard, including captions, column headers and table cells.

Readers of a standard rarely start at the beginning. A reader who follows a cross-reference to one statement, or looks up one row of a table, hasn't read the sentence that a pronoun depends on. Even a reader of the whole text can pick the wrong noun when a sentence contains two. In “The workflow reads the rule before the connector changes it”, the reader can't tell whether the connector changes the workflow or the rule. A wrong guess leads to a wrong configuration. The cost of repeating the noun is a longer and sometimes less elegant sentence, which is a small price in a document that people use to check their work.

Statement 2.9.1 keeps ordinary sentences readable. In “An author who breaks a statement must document their reason”, the pronoun is close to the noun, and no other noun fits.

Replacing the pronoun is only the first step, because the noun can be vague as well. A column header “Where it is set” is unclear, and “Where the field is set” still leaves open which field and which place. “Where in the monitoring product the engineer sets the tag” answers both questions.

### Narrative commentary (Statements 4.1 to 4.5)

Explicit “What / Where / Why / How” labels make each commentary subsection read like a form. A narrative covers the same ground more naturally. The first paragraph says what the practice is, and where the practice applies when the place qualifies the practice. The following paragraphs explain why the practice exists, including the trade-offs against the alternatives. How-to material follows only when the reader needs instructions. Not every practice needs a where or a how, but every practice needs a what and a why. The why is the most important part, because the why lets a reader decide what to do in a situation the statements did not foresee.

Referring to statements by number (“Statement 2.3”) ties the explanation to the statement that the explanation supports, and lets a reader move between the two. Use the word “statement”, not “section”, because statements are numbered requirements, not document structure.

## References

1. [Key Words for Authoring Technical Standards](https://github.com/gxbrooks/meta-standards/blob/main/keywords-for-standards.md)
2. [Technical Writing: Active vs. Passive voice](https://medium.com/@DaphneWatson/technical-writing-active-vs-passive-voice-485dfaa4e498#:~:text=Active%20voice%20is%20considered%20more,preferred%20choice%20for%20Technical%20writing.&text=When%20using%20passive%20voice%2C%20the,used%20to%20create%20passive%20voice.)
3. [RFC 2360 Guide for Internet Standards Writers](https://www.rfc-editor.org/rfc/rfc2360.html)

