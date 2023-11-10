Description of FUDforum table '''fud30_bookmarks'''. This table was added with FUDforum 2.8.1 to track topics that users have bookmarked.

== Fields ==
{| class="wikitable sortable"
|-
! Column Name !! Datatype !! Can be Null? !! Key? || Default !! Description
|-
|-
| <s>id</s> || <s>int(11)</s> || <s>NO</s> || <s>PRI</s> || - || <s>auto_increment</s> (removed in FUDforum 3.0.2)
|-
| user_id || int(11) || NO || MUL || - || References [[fud30_users]].id.
|-
| thread_id || int(11) || NO || - || - || References [[fud30_thread]].id.
|}

== Keys ==
{| class="wikitable sortable"
|-
! Index Name !! Uniqueness !! Column Name !! Seq in index !! Comments
|-
|-
| PRIMARY || UNIQUE || user_id || 1 || 
|-
| PRIMARY || UNIQUE || thread_id || 2 || 
|}
