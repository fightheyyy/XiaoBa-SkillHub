# XiaoBa SkillHub

XiaoBa SkillHub is the public registry source for XiaoBa CLI skills.

The dashboard Skill Store reads `registry.json` from this repository:

```text
https://raw.githubusercontent.com/fightheyyy/XiaoBa-SkillHub/main/registry.json
```

## Registry Format

`registry.json` is a JSON array. Each entry describes one installable skill:

```json
{
  "name": "academic-search",
  "description": "学术论文搜索：通过 Semantic Scholar / arXiv 搜索论文、获取论文详情、引用关系和推荐",
  "category": "科研",
  "recommended": false,
  "repo": "https://github.com/fightheyyy/xiaoba-skill-academic-search"
}
```

Required fields:

- `name`: skill name shown in XiaoBa.
- `description`: short description for the Skill Store.
- `category`: display category.
- `recommended`: whether the skill should be highlighted.
- `repo`: GitHub repository URL used for installation.

## Current Policy

This registry currently tracks skills maintained under the `fightheyyy` GitHub organization/user.

