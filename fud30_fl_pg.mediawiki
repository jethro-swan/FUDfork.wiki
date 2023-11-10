Description of FUDforum table '''fud30_fl_pg'''. Lock table for static forum pages. This tables is and should remain empty. We lock it before writing to the forum's page message file to prevent corruption (DB level mutex).

== Fields ==
{| class="wikitable sortable"
|-
! Column Name !! Datatype !! Can be Null? !! Key? || Default !! Description
|-
| id || int(11) || YES || - || - || -
|}

== Keys ==
{| class="wikitable sortable"
|-
! Index Name !! Uniqueness !! Column Name !! Seq in index !! Comments
|-
|}