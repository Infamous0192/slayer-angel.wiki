# 1 Intoduction
## 1.1 Purpose & Objective
## 1.2 Project Scope
# 2 Technical Overview
## 2.1 Target System Requirement
* **Platform/OS**: Android 5
* **RAM**: 512 MB
## 2.2 Tools Used
| User | Tool | Version |
| ---------- | ------------- | ------------- |
| Programmer | Unity | 2018.3.3f1 |
| Programmer | Android SDK | Platform API 26 |
| Programmer | Firebase Storage SDK | 8.3.0 |
| Programmer | Firebase Analytics SDK | 8.3.0 |
## 2.3 Engines & Middlewares
## 2.4 File Format
| Type| Format | Description |
| ---------- | ------------- | ------------- |
| Assets | .png | Digunakan untuk sprites dari game  |
| Code Script| .cs | Game Script |
## 2.5 Technical Code
* **Platform/OS**: Android OS
* **Programming Language**: C#
# 3 Technical Feature
## 3.1 Save Progress Data
Progress dari pemain akan tersimpan di localStorage dan di cloud menggunakan platform firebase. Berikut adalah data pemain yang akan disimpan oleh sistem.
### 3.1.1 Player Stats
Berisikan stats dari player.
```json
{
  "Gold": "double, jumlah gold yang dimiliki",
  "AttackPower": "double",
  "MaxHealth": "double",
  "MaxMana": "double",
  "CurrentHealth": "double",
  "CurrentMana": "double"
}
```
### 3.1.2 Stage Completion
Berisikan informasi Completion pada suatu Stage.
```json
{
  "[STAGE_CODE]": {
    "MaxDistance": "number, jarak maksimal yang ditempuh pemain",
    "Checkpoint": "[0-9], berupa index array pada checkpoint",
    "EnemyKilled": "number, jumlah musuh yang dikalahkan"
  }
}
```
### 3.1.3 Character Upgrade
Berisikan apa saja upgrade yang dimiliki oleh pemain.
```json
{
  "[CHAR_UPGRADE_CODE]": "number, berisi level dari upgrade"
}
```
### 3.1.4 Skills
Berisikan skill apa saja yang dimiliki pemain dan level dari skill tersebut.
```json
{
  "[SKILL_CODE]": {
    "IsUnlocked": "boolean",
    "Level": "number, berisi level dari skill"
  }
}
```
### 3.1.5 Skill Slot
Berisikan slot skill pada karakter. Berupa array dengan panjang 4 atau maksimum slot dari skill.
```json
[
  {
    "IsUnlocked": "boolean",
    "SkillCode": "[SKILL_CODE]"
  }
]
```
### 3.1.6 Base Upgrade
In Progress
### 3.1.7 Summary
```json
{
  "Stats": {
    "Gold": "double, jumlah gold yang dimiliki",
    "AttackPower": "double",
    "MaxHealth": "double",
    "MaxMana": "double",
    "CurrentHealth": "double",
    "CurrentMana": "double"
  },
  "Stage": {
    "[STAGE_CODE]": {
      "MaxDistance": "number, jarak maksimal yang ditempuh pemain",
      "Checkpoint": "[0-9], berupa index array pada checkpoint",
      "EnemyKilled": "number, jumlah musuh yang dikalahkan"
    }
  },
  "Character": {
    "[CHAR_UPGRADE_CODE]": "number, berisi level dari upgrade"
  },
  "Skill": {
    "[SKILL_CODE]": {
      "IsUnlocked": "boolean",
      "Level": "number, berisi level dari skill"
    }
  },
  "Slot": [
    {
      "IsUnlocked": "boolean",
      "SkillCode": "[SKILL_CODE]"
    }
  ]
}
```
# 4 Technical Design
## 4.1 Class Diagram
## 4.2 Activity Diagram
# 5 Administrative Data
# 6 Reusable Codes