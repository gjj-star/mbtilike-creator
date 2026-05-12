# Scoring Algorithm Reference

## Likert 5点量表评分

### 分数映射

| 选项 | 索引 | 分数 |
|------|------|------|
| 😠 强烈反对 | 0 | -2 |
| 😕 略反对 | 1 | -1 |
| 😐 中立 | 2 | 0 |
| 🙂 略赞同 | 3 | +1 |
| 😊 强烈赞同 | 4 | +2 |

### 题目数据结构

```javascript
{
  id: 1,
  text: '题目文本',
  cat: 'dimension_name',
  score: {
    left_pole: [2, 1, 0, -1, -2],   // 选择索引0-4时，left_pole得分
    right_pole: [-2, -1, 0, 1, 2]    // 选择索引0-4时，right_pole得分
  }
}
```

### 维度得分计算

```javascript
function calcDimensionScore(answers, questions, dimension) {
  let leftScore = 0, rightScore = 0;

  for (const ans of answers) {
    const q = questions.find(q => q.id === ans.questionId);
    if (!q || q.cat !== dimension) continue;

    leftScore += q.score.left_pole[ans.optionIndex];
    rightScore += q.score.right_pole[ans.optionIndex];
  }

  return { leftScore, rightScore };
}
```

### 百分比计算

```javascript
function calcPercentage(leftScore, rightScore) {
  const total = Math.abs(leftScore) + Math.abs(rightScore);
  if (total === 0) return 50; // 中立

  const dominant = Math.max(Math.abs(leftScore), Math.abs(rightScore));
  return Math.round((dominant / total) * 100);
}
```

### 强度判定

```javascript
function determineStrength(leftScore, rightScore) {
  const total = Math.abs(leftScore) + Math.abs(rightScore);
  if (total === 0) return 'none';

  const ratio = Math.max(Math.abs(leftScore), Math.abs(rightScore)) / total;

  if (ratio >= 0.72) return 'fanatic';  // 极端
  if (ratio >= 0.55) return 'normal';   // 普通
  return 'none';                         // 无明显倾向
}
```

### 结果匹配

```javascript
function matchResult(ethics, resultTypes) {
  return resultTypes.map(type => {
    let score = 0, maxScore = 0;

    for (const [dim, required] of Object.entries(type.req.ethics)) {
      maxScore += required === 'fanatic' ? 8 : 5;
      const actual = ethics.get(dim);

      if (actual === required) {
        score += required === 'fanatic' ? 8 : 5;
      } else if (actual === 'normal' && required === 'fanatic') {
        score += 3; // 部分匹配
      }
    }

    return { type, score: maxScore > 0 ? score / maxScore : 0 };
  }).sort((a, b) => b.score - a.score);
}
```

## 改进版算法（SGTI v2）

### 复合 Gestalt 检测

```javascript
function isGestalt(axisScores) {
  // 40% 分歧度 + 40% 中立轴数 + 20% 低总分
  const divergence = axisScores.reduce((sum, s) => {
    const d = Math.abs(s.leftScore - s.rightScore);
    const t = Math.abs(s.leftScore) + Math.abs(s.rightScore);
    return sum + (t > 0 ? d / t : 0);
  }, 0) / axisScores.length;

  const neutralCount = axisScores.filter(s =>
    Math.abs(s.leftScore) < 3 && Math.abs(s.rightScore) < 3
  ).length / axisScores.length;

  const totalScore = axisScores.reduce((sum, s) =>
    sum + Math.abs(s.leftScore) + Math.abs(s.rightScore), 0);
  const lowScore = totalScore < axisScores.length * 4 ? 1 : 0;

  const composite = divergence * 0.4 + neutralCount * 0.4 + lowScore * 0.2;
  return composite > 0.6;
}
```

### 多思潮组合匹配

```javascript
function matchWithSynergy(ethics, resultTypes) {
  const synergies = [
    ['authoritarian', 'militarist'],
    ['egalitarian', 'xenophile'],
    ['spiritualist', 'authoritarian'],
    ['materialist', 'egalitarian'],
    // ... 更多协同组合
  ];

  return resultTypes.map(type => {
    let score = 0, maxScore = 0;
    let matched = [];

    for (const [dim, required] of Object.entries(type.req.ethics)) {
      maxScore += required === 'fanatic' ? 8 : 5;
      const actual = ethics.get(dim);

      if (actual === required) {
        score += required === 'fanatic' ? 8 : 5;
        matched.push(dim);
      } else if (actual === 'normal' && required === 'fanatic') {
        score += 3;
      }
    }

    // 协同加成
    if (matched.length >= 2) {
      for (const [a, b] of synergies) {
        if (matched.includes(a) && matched.includes(b)) {
          score += 2;
          break;
        }
      }
    }

    return {
      type,
      score: maxScore > 0 ? score / maxScore : 0,
      reasons: matched
    };
  }).sort((a, b) => b.score - a.score);
}
```
