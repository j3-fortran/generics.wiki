# 2023-07-03

## Attendees
  - Tom 
  - Brad
  - Ondrej
  - Magne
  - Arjen

Primary discussion was concerning how/when to distinguish deferred constants with regard to interface checking for strong concepts.  Two primary proposals were:
   1. Disallow expressions involving deferred constant.   Use additional deferred constants when necessary.   This is the safer option, but has some annoying consequences.   Likely we would augment with "logical requirements" that express additional constraints among related deferred constants.
   2. Variant proposal from Ondrej is to treat different expressions as different values.   So `M+N` is different than `N+M` when N and M are deferred.   We were a bit concerned that this would not completely circumvent the quagmire, and at least one of us (Tom) is concerned that it will be strongly rejected at plenary (read Malcolm) as compilers ought to be allowed to see that two equivalent expressions are equivalent.  We might break existing parsers for example.

We briefly discussed "simplified templates"  (new syntax fro single procedure use cases).  After a bit of 'splaining to Tom, we found we were all on the same page.

## Note 1 - no meeting next week

## Note 2 - 2 meetings the week following.   The usual Monday telecon and a special Tuesday evening telecon with Hideto to discuss succinct instantiations of a template with multiple argument lists.

# 2023-06-26

* Initial schedule/prioritization of work items
* Discussed new refinement to the "lower bounds problem"
* Stumbled upon frustrating aspects of strong concepts involving expressions of deferred constants.   Exposes limits on what compilers can really check when compiling templates.  (Strong concept crisis.)

* Action items:
  - Tom: schedule telecon with Hideto (simplified templates)
  - Tom: post schedule to GitHub
  - Tom: Update Magne on "strong concepts crisis"
