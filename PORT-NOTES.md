# Port to Java 21 / Paper 1.21.11

Changes
- build.gradle: Java 17 -> 21 (toolchain + release), paper-api 1.20.4 -> 1.21.11-R0.1-SNAPSHOT
- plugin.yml: api-version 1.13 -> 1.21
- Attribute.GENERIC_MOVEMENT_SPEED -> Attribute.MOVEMENT_SPEED (EntitySpeedA, NoSaddleA); renamed in 1.21.3
- CheckUtils.getPotionAmplifier: removed PotionEffectType.getId() use, compares types directly
- MotionState.recordEntityDamage: matches entity types by name (ENDER_CRYSTAL/END_CRYSTAL safe); wind charge and breeze wind charge now exempt movement checks like fireballs
- CombatDamageListener: fixed unchecked (Player) cast that threw on non-player victims; mace attacks now exempt the attacker (smash / Wind Burst launch) via MotionState.recordMaceSmash()

NOT compiled: the build sandbox could not reach Maven. Run ./gradlew build with JDK 21 and fix any
remaining errors. PacketEvents 2.14.0 is left as in the original build.gradle; verify it supports 1.21.11.
