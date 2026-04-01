---
title: Technical Policies and Guidelines for Architecture Patterns
---

"A *pattern* is a careful description of a perennial solution to a recurring problem within a building context, describing one of the configurations that brings life to a building.

Each pattern describes a problem that occurs over and over again in our environment, and then describes the core solution to that problem, in such a way that you can use the solution a million times over, without ever doing it the same way twice." – Christopher Alexander.

An architecture pattern is a method of arranging blocks of functionality to address a need. Patterns can be used at the software, system, or enterprise levels. Good pattern expressions tell you how to use them, and when, why, and what trade-offs to make in doing so. Patterns can be characterized according to the type of solution they are addressing (e.g., structural or behavioral).

An important aspect of architecture patterns is to identify and document the key ideas that make a good system different from a poor system, and to assist in the design of future systems. The idea expressed in a pattern should be general enough to be applied in very different systems within its context, but still specific enough to give constructive guidance.

A pattern must characterize the problems that it is meant to solve, the context or situation where these problems arise, and the conditions under which the proposed solutions can be recommended.

Often these problems arise from a conflict of different interests or "forces". A pattern then helps to balance the forces and finally make a decision.

A pattern description follows a generic structure which includes name, description, goals and benefits, use cases and limitations, solution sketch, solution details, rationales, results, implementation, examples, and related patterns.

## Purpose

The purpose of this document is to provide guidelines to the pattern template document for authors of architecture patterns. We have designed the template to publish the patterns as web content in the new V8.5 Portal using the Base22 portal template.

## Architecture Pattern Elements

A pattern can be published in either a short or a long version. The short version focuses on the “what” parts of the pattern; the long version includes both the “what” and the “why” parts of the pattern. The pattern authors can use the single pattern template to documents all the elements in a pattern, but choose to publish either a short version or a long version based on the audience and the purpose.

The table below provides descriptions of all elements in the pattern template. The “publication” column indicates whether an element belongs to the short version or the long version.

<table>
<colgroup>
<col style="width: 16%" />
<col style="width: 25%" />
<col style="width: 58%" />
</colgroup>
<thead>
<tr>
<th>Element</th>
<th>Publication</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><p>Name</p>
<p>[Mandatory]</p></td>
<td><strong>Short version</strong></td>
<td><p>Patterns are typically shared by teams, pattern names will form a vocabulary they can share. This makes it necessary for pattern names to be easy to remember and highly descriptive. </p>
<p>Format of pattern name:</p>
<p>A meaningful word or a short phrase to refer to the pattern.</p>
<p>For example,</p>
<p>Server Virtualization</p></td>
</tr>
<tr>
<td><p>Description</p>
<p>[Mandatory]</p></td>
<td><strong>Short version</strong></td>
<td>A description of the problem indicating the intent in applying the pattern.</td>
</tr>
<tr>
<td><p>Goals and Benefits</p>
<p>[Mandatory]</p></td>
<td><strong>Short version</strong></td>
<td>A summary of the intended goals and benefits of the pattern within the context and forces described in the pattern.</td>
</tr>
<tr>
<td><p>Use Cases and Limitations</p>
<p>[Mandatory]</p></td>
<td><strong>Short version</strong></td>
<td>The preconditions and situations under which the pattern is applicable, usable, or not usable.</td>
</tr>
<tr>
<td><p>Solution Sketch</p>
<p>[Mandatory]</p></td>
<td><strong>Short version</strong></td>
<td><p>Use graphics to describe how to achieve the goals.</p>
<p>The graphics can be in black and white to be more general and abstract. Use a standard set of icons in an architecture domain to represent the building blocks in the architecture pattern.</p></td>
</tr>
<tr>
<td><p>Examples</p>
<p>[Mandatory]</p></td>
<td><strong>Short version</strong></td>
<td>Provide examples of real usages of the pattern</td>
</tr>
<tr>
<td><p>Related Patterns</p>
<p>[Mandatory]</p></td>
<td><strong>Short version</strong></td>
<td>Describe other patterns that have some relationships with the pattern, discuss the differences.</td>
</tr>
<tr>
<td><p>Solution Details</p>
<p>[Mandatory]</p></td>
<td><strong>Long version</strong></td>
<td>Describe how to achieve the goals. Identify both the static structure and dynamic behavior – the actors and their collaborations.</td>
</tr>
<tr>
<td><p>Rationales</p>
<p>[Recommended]</p></td>
<td><strong>Long version</strong></td>
<td><p>A description of forces and constraints, and how they interact/conflict with each and the intended goals. Clarify the intricacies of the problem and make explicit the trade-offs that must be considered.</p>
<p>This element can be optional, but is highly recommended to include. It is important to provide the forces, constraints and the tradeoffs of a pattern.</p></td>
</tr>
<tr>
<td><p>Results</p>
<p>[Optional]</p></td>
<td><strong>Long version</strong></td>
<td>Describe the results, side effects, and trade-offs by using the pattern, which forces have been resolved and how, and which remain unresolved.</td>
</tr>
<tr>
<td><p>Implementation</p>
<p>[Optional]</p></td>
<td><strong>Long version</strong></td>
<td>Describe an implementation of the pattern. This section is optional when it is not applicable.</td>
</tr>
</tbody>
</table>
