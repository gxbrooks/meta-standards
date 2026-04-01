---
title: Key Words for Authoring Standards
---

**Tags**: key_words authoring writing standard must must_not required shall shall_not should should_not recommended may optional

In determining the degree of compliance of an implementation or design with a standard, the standard must specify how the specifications should or should not be included in the implementation or design. To do so, the authors of the standard must include imperative key words to qualify the specification.

Within a standard one must qualify how a specification relates to the standard. Is a requirement a mandatory part of the standard or is it an exclusion from the standard? To qualify requirements within a standard we use the key words: "***must***", "***must not***", "***required***", "***shall***", "**shall not**", "***should***", "***should not***", "***recommended***", "***may***", and "***optional**.*"

<table>
<colgroup>
<col style="width: 16%" />
<col style="width: 65%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><em><strong>Key Phrase</strong></em></th>
<th style="text-align: center;"><strong>Interpretation of Key Phrase</strong></th>
<th style="text-align: center;"><strong>Precedence</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><em><strong>may</strong></em></p>
<p><em><strong>optional</strong></em></p></td>
<td>These words mean that a definition is truly optional. One may choose to include the specification in an implementation, because a particular context requires it or because it enhances the implementation while another implementer may omit the same item. In either case, the implementation is still compliant with the standard.</td>
<td>Highest</td>
</tr>
<tr>
<td><p><em><strong>should</strong></em></p>
<p><em><strong>recommended</strong></em></p></td>
<td>These words mean that there may exist valid reasons in particular circumstances to ignore a particular specification, but the full implications must be understood and carefully weighed before choosing a different course. In general, you should regard such definitions as best practices and include them in your implementations.</td>
<td>Highest best practice</td>
</tr>
<tr>
<td><p><em><strong>should not</strong></em></p>
<p><em><strong>not recommended</strong></em></p></td>
<td>These phrases mean that there may exist valid reasons in particular circumstances when the particular behavior is acceptable or even useful, but the full implications should be understood and the case carefully weighed before implementing any behavior described with this label. In general, you should regard such definitions as worst practice, though there may be exceptions.</td>
<td>Best practice</td>
</tr>
<tr>
<td><p><em><strong>must</strong></em></p>
<p><em><strong>required</strong></em></p>
<p><em><strong>shall</strong></em></p></td>
<td>These words mean that the specification is an absolute requirement of the standard.</td>
<td>Highest imperative</td>
</tr>
<tr>
<td><p><em><strong>must not</strong></em></p>
<p><em><strong>shall not</strong></em></p></td>
<td>These phrases mean that the specification is an absolute prohibition of the standard.</td>
<td>Second highest imperative</td>
</tr>
</tbody>
</table>

The above imperatives must be used with care and sparingly. In particular, they *must* only be used where it is actually required to determine to what degree an implementation is compliant with a standard. They must not be used to try to impose a particular method on implementers where the method is not required for compliance.

You should avoid conflicts between rules. However, if two rules in a standard are at odds, then the precedence column indicates which rule takes precedence over the conflicting rule. Even though an ***optional*** rule has the least import it takes the highest precedence when in conflict with a ***must*** or ***should*** rule. This is a little counter intuitive. When an ***optional*** rule conflicts with a ***must*** rule it the ***optional*** rule allows for an exception the ***must*** rule. You can think of this situation as a standard exception to the standard.

# External References

[Key words for use in RFCs to Indicate Requirement Levels, ITEF RFC 2119](https://www.ietf.org/rfc/rfc2119.txt) – The imperative key words used in this specification are adapted directly from [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt). We depart from the garish, uppercase convention in [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt) and use a bold, italic font instead.
