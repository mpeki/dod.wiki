![datamodel](https://user-images.githubusercontent.com/21570176/234499176-e17d4496-03a4-4a80-b22b-389becfb1bd6.png)

@startuml
!theme plain
top to bottom direction
skinparam linetype ortho

class DATABASECHANGELOG {
   ID: varchar(255)
   AUTHOR: varchar(255)
   FILENAME: varchar(255)
   DATEEXECUTED: datetime
   ORDEREXECUTED: int
   EXECTYPE: varchar(10)
   MD5SUM: varchar(35)
   DESCRIPTION: varchar(255)
   COMMENTS: varchar(255)
   TAG: varchar(255)
   LIQUIBASE: varchar(20)
   CONTEXTS: varchar(255)
   LABELS: varchar(255)
   DEPLOYMENT_ID: varchar(10)
}
class DATABASECHANGELOGLOCK {
   LOCKED: bit(1)
   LOCKGRANTED: datetime
   LOCKEDBY: varchar(255)
   ID: int
}
class base_body {
   body_type: varchar(31)
   total_hp: int
   total_max_hp: int
   chest_hp: int
   chest_max_hp: int
   head_hp: int
   head_max_hp: int
   left_arm_hp: int
   left_arm_max_hp: int
   left_leg_hp: int
   left_leg_max_hp: int
   right_arm_hp: int
   right_arm_max_hp: int
   right_leg_hp: int
   right_leg_max_hp: int
   stomach_hp: int
   stomach_max_hp: int
   id: bigint
}
class base_trait {
   current_value: int
   group_value: int
   start_value: int
   trait_name: varchar(255)
   id: bigint
}
class base_trait_rule {
   base_trait_die_roll: varchar(255)
   base_trait_hero_die_roll: varchar(255)
   base_trait_name: varchar(255)
   id: bigint
}
class character_skill {
   experience: int
   fv: int
   skill_key: varchar(255)
   id: bigint
}
class character_skill_mapping {
   character_id: bigint
   skill_id: bigint
}
class character_template {
   body_type_class: varchar(255)
   name: varchar(255)
   id: bigint
}
class character_template_base_trait_rules {
   character_template_id: bigint
   base_trait_rules_id: bigint
}
class character_trait_mapping {
   character_id: bigint
   base_trait_id: bigint
}
class dodcharacter {
   age_group: varchar(32)
   base_skill_points: int
   damage_bonus: varchar(32)
   favorite_hand: smallint
   hero: bit(1)
   hero_points: int
   beard_length: smallint
   eye_color: smallint
   hair_color: smallint
   hair_length: smallint
   voice: smallint
   name: varchar(255)
   social_status: smallint
   state: varchar(32)
   body_id: bigint
   race_id: bigint
   id: bigint
}
class race {
   name: varchar(255)
   character_template_id: bigint
   id: bigint
}
class skill {
   base_chance: smallint
   category: smallint
   skill_group: smallint
   skill_key: varchar(255)
   price: int
   trait_name: smallint
   id: bigint
}

character_skill_mapping              -[#595959,plain]-^  character_skill                     : "skill_id:id"
character_skill_mapping              -[#595959,plain]-^  dodcharacter                        : "character_id:id"
character_skill_mapping              -[#595959,plain]-^  skill                               : "skill_id:id"
character_template_base_trait_rules  -[#595959,plain]-^  base_trait_rule                     : "base_trait_rules_id:id"
character_template_base_trait_rules  -[#595959,plain]-^  character_template                  : "character_template_id:id"
character_trait_mapping              -[#595959,plain]-^  base_trait                          : "base_trait_id:id"
character_trait_mapping              -[#595959,plain]-^  dodcharacter                        : "character_id:id"
dodcharacter                         -[#595959,plain]-^  base_body                           : "body_id:id"
dodcharacter                         -[#595959,plain]-^  race                                : "race_id:id"
race                                 -[#595959,plain]-^  character_template                  : "character_template_id:id"
@enduml
<!--
@startuml
!theme plain
top to bottom direction
skinparam linetype ortho

class DATABASECHANGELOG {
   ID: varchar(255)
   AUTHOR: varchar(255)
   FILENAME: varchar(255)
   DATEEXECUTED: datetime
   ORDEREXECUTED: int
   EXECTYPE: varchar(10)
   MD5SUM: varchar(35)
   DESCRIPTION: varchar(255)
   COMMENTS: varchar(255)
   TAG: varchar(255)
   LIQUIBASE: varchar(20)
   CONTEXTS: varchar(255)
   LABELS: varchar(255)
   DEPLOYMENT_ID: varchar(10)
}
class DATABASECHANGELOGLOCK {
   LOCKED: bit(1)
   LOCKGRANTED: datetime
   LOCKEDBY: varchar(255)
   ID: int
}
class base_body {
   body_type: varchar(31)
   total_hp: int
   total_max_hp: int
   chest_hp: int
   chest_max_hp: int
   head_hp: int
   head_max_hp: int
   left_arm_hp: int
   left_arm_max_hp: int
   left_leg_hp: int
   left_leg_max_hp: int
   right_arm_hp: int
   right_arm_max_hp: int
   right_leg_hp: int
   right_leg_max_hp: int
   stomach_hp: int
   stomach_max_hp: int
   id: bigint
}
class base_trait {
   current_value: int
   group_value: int
   start_value: int
   trait_name: varchar(255)
   id: bigint
}
class base_trait_rule {
   base_trait_die_roll: varchar(255)
   base_trait_hero_die_roll: varchar(255)
   base_trait_name: varchar(255)
   id: bigint
}
class character_skill {
   experience: int
   fv: int
   skill_key: varchar(255)
   id: bigint
}
class character_skill_mapping {
   character_id: bigint
   skill_id: bigint
}
class character_template {
   body_type_class: varchar(255)
   name: varchar(255)
   id: bigint
}
class character_template_base_trait_rules {
   character_template_id: bigint
   base_trait_rules_id: bigint
}
class character_trait_mapping {
   character_id: bigint
   base_trait_id: bigint
}
class dodcharacter {
   age_group: varchar(32)
   base_skill_points: int
   damage_bonus: varchar(32)
   favorite_hand: smallint
   hero: bit(1)
   hero_points: int
   beard_length: smallint
   eye_color: smallint
   hair_color: smallint
   hair_length: smallint
   voice: smallint
   name: varchar(255)
   social_status: smallint
   state: varchar(32)
   body_id: bigint
   race_id: bigint
   id: bigint
}
class race {
   name: varchar(255)
   character_template_id: bigint
   id: bigint
}
class skill {
   base_chance: smallint
   category: smallint
   skill_group: smallint
   skill_key: varchar(255)
   price: int
   trait_name: smallint
   id: bigint
}

character_skill_mapping              -[#595959,plain]-^  character_skill                     : "skill_id:id"
character_skill_mapping              -[#595959,plain]-^  dodcharacter                        : "character_id:id"
character_skill_mapping              -[#595959,plain]-^  skill                               : "skill_id:id"
character_template_base_trait_rules  -[#595959,plain]-^  base_trait_rule                     : "base_trait_rules_id:id"
character_template_base_trait_rules  -[#595959,plain]-^  character_template                  : "character_template_id:id"
character_trait_mapping              -[#595959,plain]-^  base_trait                          : "base_trait_id:id"
character_trait_mapping              -[#595959,plain]-^  dodcharacter                        : "character_id:id"
dodcharacter                         -[#595959,plain]-^  base_body                           : "body_id:id"
dodcharacter                         -[#595959,plain]-^  race                                : "race_id:id"
race                                 -[#595959,plain]-^  character_template                  : "character_template_id:id"
@enduml
-->