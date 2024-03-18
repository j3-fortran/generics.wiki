# 2024-03-11 Planning


## Attendees
 - Tom
 - Brad
 - Magne
 - Aury
 - Damian
 - Jon

## Discussion

* General agreement that we would split syntax paper into smaller chunks in the hopes that pieces will pass at next J3 meeting.

* Consensus that we would drop explicit support for containers for F202y.  Powerful containers and iterators are already possible with templates - we just lose some suggestive syntax.  Intent is to return to this in F203x.

* Aury suggested that alternative approach might be better.  Much discussion about how we ended up where we are and why some variants had been rejected.

* Aury agreed to prepare a tutorial for meeting in 4 weeks that covered realistic examples with some sort of pseudo code.


-----------------------
# 2024-03-11 Syntax paper edits


## Attendees
 - Tom
 - Aury
 - Mark
 - Jon

## Discussion

Worked on main syntax paper - incorporating comments from Tom and Brad created at end of J3 meeting.

6 UTI's were identified - mostly things that were too hard to do in the limited time.

-----------------------
# 2024-02-12 STPs and DTPs


## Attendees
 - Tom
 - Brad
 - Aury
 - Mark
 - Magne
 - Damian

## Discussion

Finished up paper on detached template procedures (now 106).  Added syntax straw vote to simplified template procedures (now 105r1).
Uploaded old main syntax paper (now 107).

-----------------------
# 2024-02-05 STPs and DTPs


## Attendees
 - Tom
 - Brad
 - Lorri
 - Aury
 - Mark

## Discussion

Brad and Aury provided draft papers for requirements and specs on STPs and DTPs.   In subgroup we further refined the papers.   STP's seems done and DTP's is close.   Am going to upload STP to J3.

-----------------------

# 2024-01-29 Simplified templates

## Attendees
 - Tom
 - Brad
 - Lorri
 - Magne
 - Aury
 - Mark
 - Damian

## Discussion

We went over examples prepared by Aury showing simplified template syntax as well as some variations for full templates.


One major decision was to exclude any inference of template arguments based on actual arguments for now.   This really only works when a template procedure only has type parameters, and the number of such use cases is actually rather small.  (SWAP, REVERSE, TRANSPOSE, FINDLOC, etc.)

We generally like the idea of moving procedures provided by a regular template into the CONTAINS section of the host program unit.  Solves the "long template" issue.  Syntax for nested cases seems robust.

The issue of long argument lists was also discussed, but we are tabling that until after Feb meeting as we are behind.

Next week we should proceed with 2 info papers:

- Simplified syntax
- Moving template procedures to CONTAINS section of host program unit.

-----------------------
# 2024-01-22 Implementability

## Attendees
 - Tom
 - Brad
 - Jon
 - Magne
 - Aury
 - Mark
 - Damian

## Discussion

A small amount of discussion about simplified templates, but most discussion was about whether additional constraints are necessary to reduce the complexity of processor analysis of source code.  E.g., can INSTANTIATE reference procedures that are defined later in the module.  Sort of went in a big circle as it was found (a) not to be as hard as originally thought and (b) desirable subcases (instantiation inside of module procedure) would create the pain anyway.
-----------------------

# 2024-01-08 Simplified templates (cont'd)

## Attendees
 - Tom
 - Brad
 - Jon
 - Magne
 - Aury
 - Mark
 - Damian

## Discussion

* We have some general convergence on syntax to support simplified template use cases.  Still some minor debate on low-level details (like which brackets to use for template args).
* Modified constraint on circular references in instantiation statements with procedure template args.
* Decided another constraint is needed for circular derived types in templates, but did not yet create the text.


-------
