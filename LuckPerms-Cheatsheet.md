# 🎮 LuckPerms Command Cheat Sheet (Markdown Table)

## 📌 Core Commands

| Action | Command | Notes | 
| --- | --- | --- | 
| **List all groups** | `lp listgroups` | Shows every group on the server | 
| **Create a group** | `lp group <group> create` | Creates a new empty group | 
| **Delete a group** | `lp group <group> delete` | Removes the group entirely | 
| **View group info** | `lp group <group> info` | Shows permissions + parents | 
| **View user info** | `lp user <player> info` | Shows groups + permissions | 
---

## 👥 Group Membership

| Action | Command | Notes | 
| --- | --- | --- | 
| **Add user to group** | `lp user <player> parent add <group>` | Most common operation | 
| **Remove user from group** | `lp user <player> parent remove <group>` | Removes role | 
| **Set user’s primary group** | `lp user <player> parent set <group>` | Replaces all parents | 
---

## 🔐 Permissions (Groups)

| Action | Command | Notes | 
| --- | --- | --- | 
| **Give permission to group** | `lp group <group> permission set <permission> true` | Standard allow | 
| **Deny permission** | `lp group <group> permission set <permission> false` | Explicit deny | 
| **Remove permission** | `lp group <group> permission unset <permission>` | Clean removal | 
| **List group permissions** | `lp group <group> permission info` | Shows all perms | 
---

## 🔐 Permissions (Users)

| Action | Command | Notes | 
| --- | --- | --- | 
| **Give user a permission** | `lp user <player> permission set <permission> true` | Rarely needed | 
| **Remove user permission** | `lp user <player> permission unset <permission>` | Cleans override | 
| **Deny user permission** | `lp user <player> permission set <permission> false` | Overrides group | 
---

## 🌍 Default Group (Everyone)

| Action | Command | Notes | 
| --- | --- | --- | 
| **Give default permission** | `lp group default permission set <permission> true` | Applies to all players | 
| **Remove default permission** | `lp group default permission unset <permission>` | Removes global access | 
---

## 🧪 Debugging & Troubleshooting

| Action | Command | Notes | 
| --- | --- | --- | 
| **Verbose mode ON** | `lp verbose on` | Shows what’s being denied in real time | 
| **Verbose mode OFF** | `lp verbose off` | Always turn off after testing | 
| **Check a permission** | `lp check <permission>` | Shows allow/deny source | 
| **Reload LuckPerms** | `lp reload` | Reloads configs without restart | 
---

## 🗂️ Tracks (Optional Ranking System)

| Action | Command | Notes | 
| --- | --- | --- | 
| **Create a track** | `lp track <track> create` | Example: `staff` | 
| **Add group to track** | `lp track <track> append <group>` | Adds rank to ladder | 
| **Promote user** | `lp user <player> promote <track>` | Moves up track | 
| **Demote user** | `lp user <player> demote <track>` | Moves down track | 
---

## 🧹 Cleanup Commands

| Action | Command | Notes | 
| --- | --- | --- | 
| **Clear all permissions from group** | `lp group <group> clear` | Dangerous — wipes everything | 
| **Clear all permissions from user** | `lp user <player> clear` | Removes all user‑specific perms | 