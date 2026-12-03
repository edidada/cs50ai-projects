# Analysis

Evidence: real bert-base-uncased inference in Actions run 47124995633,
model revision 86b5e0934494bd15c9632b12f734a8a67f723594.
Layer and head numbers below are one-based. Rows are attending tokens;
columns are attended tokens. The four referenced diagrams were visually inspected.

## Layer 8, Head 5

In these examples, the subject noun attends most strongly to its preceding
determiner: cat -> the has weight 0.635071 and dog -> the has weight 0.724551.
This suggests a noun-to-determiner association, distinct from the specification's
example of attending to the following token. It is an observation from two
sentences, not proof that this head recognizes all determiner relationships;
other rows also attend to special tokens or to themselves.

Example Sentences:
- The cat sat on the [MASK].
- The dog slept beside the [MASK].

Diagrams: 0/Attention_Layer8_Head5.png and 1/Attention_Layer8_Head5.png
in the attention-results artifact of run 47124995633.

## Layer 9, Head 11

The subject pronoun's strongest attention target is the earlier person's name:
she -> alice has weight 0.813702 and he -> john has weight 0.685652, even with
Mary intervening in the second sentence. This is consistent with an association
between a pronoun and a plausible antecedent. Attention alone is not a causal
explanation or proof of correct general coreference resolution, and the head
also assigns substantial weight to special tokens in other rows.

Example Sentences:
- Alice said that she loved her [MASK].
- John told Mary that he lost his [MASK].

Diagrams: 2/Attention_Layer9_Head11.png and 3/Attention_Layer9_Head11.png
in the attention-results artifact of run 47124995633.
