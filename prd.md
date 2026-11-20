# 📋 PRD: Pentecenter Trade Booster

## 🎯 Goal
Enhance the civilian Pentecenter (GUID 37222) and Nile ship (GUID 154038) for trade route efficiency and survivability without altering other ships.

## 📦 Scope
In-scope: Cargo, movement, health, build time, and module properties for GUIDs 37222 and 154038, as set in `assets.xml`.
Out-of-scope: Changes to Trireme (37223), Quinquireme (37224), costs, maintenance, asset pools, or additional ship GUIDs.

## ⚙️ Current Modified Stats (Retained)
- 📦 **Cargo Slots:** 9
- ⚡ **Base Speed:** 30.0 | Accel: 3 | Decel: 3 | Rotation: 50
- 🔧 **Module Slots:** 2
- ❤️ **Health:** 4000
- ⏱️ **Build Time:** 10 seconds

## 💡 Rationale
High cargo + extreme speed minimize turnaround time on trade loops. Reinforced health (4000) prevents easy loss to incidental attacks while remaining a non-combat civilian vessel. Keeping module slots at 2 avoids excessive customization impact.

## 🚫 Non-Goals
- Do not balance speed downward at this time.
- Do not introduce upkeep or cost adjustments.
- Do not touch other ship GUIDs or broader naval balance.

## ⚠️ Risks & Mitigations
- ⚡ **Risk:** Speed 30 may trivialize logistics. **Mitigation:** User may manually lower `<BaseSpeed>` later if desired.
- ❤️ **Risk:** High health could encourage misuse in combat. **Mitigation:** No offensive stat changes; modules limited to 2.
- ⏱️ **Risk:** Fast build time (10s) could inflate early economy scaling. **Mitigation:** Single ship type only; player discretion.

## ✅ Testing Checklist
1. Build a new Pentecenter and Nile ship after enabling the mod.
2. Verify cargo UI shows 9 slots without layout issues.
3. Confirm movement speed visually vs vanilla comparison.
4. Simulate minor combat encounter; ensure durability feels increased.
5. Confirm other ships retain vanilla stats.

## 📊 Success Metrics
- ✅ Player reports reduced route cycle times.
- ✅ No crashes or UI anomalies (cargo slots render properly).
- ✅ Other ships unaffected.

## 🔮 Future Optional Adjustments (Not Planned Now)
- Tone speed down to 6–8 for balance.
- Adjust cargo to 6–8 if UI issues or economy distortion appear.
- Add cost scaling to offset performance.

## 🏷️ Version
The last released version is **1.1.1**. The Nile ship target is documented under Unreleased in `CHANGELOG.md`.