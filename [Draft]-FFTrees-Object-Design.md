
The goal of this page is to document a proposed set of object designs

# Objects

|Object|Description|Resolution|
|:------|:-----------|:----|
|definitions_level|Definitions of tree(s)|Tree:Level|
|outcomes_level|Outcomes of tree decisions |Tree:Level|
|outcomes_tree|Outcomes of fft decisions|Tree|

# fftrees

```
-definitions
  - tree_definitions
- tree_stats
  - train
  - test
-level_stats
  - train
  - test
-decisions
  - train
  - test
- accuracy
  - train
  - test
- params
  - formula
  - algorithm
  - goal
  - max.levels
  - ...
```

# definitions

Definitions of FFTs

## definitions_tree

### Example

|tree|in_words|n_levels|n_cues|
|:----|:------|:-------|:----|
|1|If thal = [rd, fd] then decide Diseased. If cp != [a], then decide Healthy. If ca <= 0 then decided Healthy, otherwise decide Diseased|3|3|
|2|If thal != [rd, fd] then decide Healthy, otherwise decide Diseased|1|1|

### Columns

|Column|Definition|Type|
|:----|:-----|:----|
|tree|The tree index|integer|
|in_words|The tree definition in words|character|
|n_levels|The number of levels in the tree|integer|
|n_cues|The number of cues used in the tree|integer|


## definitions_level
 
* A tbl with one-row-per tree / level combination in the tree.

### Example

|tree|level|in_words|cue_class|cue_name|decision_direction|decision_threshold|decision_outcome|
|:----|:----|:----|:----|:----|:----|:----|:-----|
|1|1|If thal = [rd, fd] then decide Diseased|factor|thal|=|[rd, fd]|TRUE|
|1|2|If cp != [a], then decide Healthy|factor|cp|!=|[a]|FALSE|
|1|3|If ca <= 0 then decided Healthy, otherwise decide Diseased|numeric|ca|<|0|FALSE|
|2|1|...|...|...|...|...|
|2|2|...|...|...|...|...|

### Columns 

|Column|Definition|Type|
|:----|:-----|:----|
|tree|The tree index|integer|
|level|The level index|integer|
|in_words|A description of the level 'in words'|integer|
|cue_class|The class of the cue at the level|character|
|cue_name|The name of the cue at the level|character|
|decision_direction|The direction of the decision for the current level| character|
|decision_threshold|The threshold for the decision at the current level|character|
|decision_outcome|The outcome of the decision at the current level|logical|

# outcomes

Outcome information at different levels of aggregation.

## outcomes_tree

Outcomes at the tree level

### Example

|tree|n_decide|n_hi|n_mi|n_cr|n_fa|n_correct|n_error|cost|p_correct|p_error|
|:----|:----|:----|:----|:----|:----|:----|:----|:-----|:-----|:----|
|1|30|8|2|12|8|20|10|10|.67|33|
|2|x|x|x|x|x|x|x|x|x|x|
|3|x|x|x|x|x|x|x|x|x|x|

### Columns

|Column|Definition|Type|
|:----|:-----|:----|
|tree|The tree index|integer|
|n_decide|The number of cases decided by this tree|Integer|
|n_hi|The number of hits across all tree levels|integer|
|n_mi|The number of misses across all level|integer|
|n_cr|The number of correct rejections across all tree levels|integer|
|n_fa|The number of false alarms across all tree levels|integer|
|n_correct|The number of total correct decisions at this level|integer|
|n_error|The number of error decisions across all tree levels|integer|
|cost|The total cost across all decisions across all tree levels|numeric|
|p_correct|The proportion of decisions that are correct across all tree levels|integer|
|p_error|The proportion of decisions hat are errors across all tree levels|integer|

## outcomes_level

Outcomes at the tree:level level

### Example

|tree|level|n_decide|p_decide|n_hi|n_mi|n_cr|n_fa|n_correct|n_error|p_correct|p_error|cost|n_cum_decide|p_cum_decide|n_cum_hi|n_cum_mi|n_cum_cr|n_cum_fa|n_cum_correct|n_cum_error|p_cum_correct|p_cum_error|cost_cum|
|:----|:----|:----|:----|:----|:----|:----|:----|:----|:-----|:-----|:-----|:----|:----|:----|:----|:----|:----|:----|:-----|:-----|:-----|:-----|:-----|
|1|1|10|.10|8|2|NA|NA|8|2|.80|.2|4|
|1|2|5|.20|8|2|NA|NA|8|2|.80|.2|2|
|1|3|20|.10|8|2|NA|NA|8|2|.80|.2|4|
|2|1|x|x|x|x|x|x|x|x|x|x|4|
|2|2|x|x|x|x|x|x|x|x|x|x|6|
|2|3|x|x|x|x|x|x|x|x|x|x|10|

### Columns

|Column|Definition|Type|
|:----|:-----|:----|
|tree|The tree index|integer|
|level|The level index within a tree|integer|
|n_decide|The number of cases decided at this level|Integer|
|p_decide|The proportion of all cases in the data decided at this level|numeric|
|n_hi|The number of hits at this level|integer|
|n_mi|The number of misses at this level|integer|
|n_cr|The number of correct rejections at this level|integer|
|n_fa|The number of false alarms at this level|integer|
|n_correct|The number of total correct decisions at this level|integer|
|n_error|The number of error decisions at this level|integer|
|p_correct|The proportion of decision at this level that are correct|numeric|
|p_error|The proportion of decision at this level that are errors|numeric|
|cost|The total cost across all decisions at this level|numeric|
|n_cum_decide|The cumulative number of decisions made up to and including this level|integer|
|p_cum_decide|The cumulative proportion of decisions made up to and including this level|integer|
|n_cum_hi|The cumulative number of hits up to and including this level|integer|
|n_cum_mi|The cumulative number of misses up to and including  this level|integer|
|n_cum_cr|The cumulative number of correct rejections up to and including  this level|integer|
|n_cum_fa|The cumulative number of false alarms up to and including  this level|integer|
|n_cum_correct|The cumulative number of total correct decisions up to and including  this level|integer|
|n_cum_error|The cumulative number of error decisions up to and including  this level|integer|
|p_cum_correct|The cumulative proportion of decision up to and including  this level that are correct|integer|
|p_cum_error|The cumulative proportion of decision up to and including  this level that are errors|integer|
|cost_cum|The cumulative total cost across all decisions up to and including this level|numeric|## ## 

## outcomes_case

Decisions and outcomes made at the case level 

### Example

|tree|case|truth|decision|decision_level|decision_cue|is_correct|is_hi|is_mi|is_cr|is_fa|cost|
|:---|:---|:----|:--------------|:-------------|:----|:---------|:-------|:----|:----|:----|:----|
|1|1|TRUE|TRUE|1|"sex"|TRUE|TRUE|FALSE|FALSE|1|
|1|2|TRUE|FALSE|2|"age"|FALSE|FALSE|TRUE|FALSE|1|

### Columns

|Column|Definition|Type|
|:----|:-----|:----|
|tree|The tree index|integer|
|case|The case index (corresponding to the original data order)|integer|
|truth|The true criterion value for the case|logical|
|decision|The tree decision for the case|logical|
|decision_level|The level at which the case was decided|integer|
|decision_cue|The cue used to make the decision for the case|character|
|is_correct|Was the decision correct?|logical|
|is_hi|Was the decision a hit?|logical|
|is_mi|Was the decision a miss?|logical|
|is_cr|Was the decision a correct rejection?|logical|
|is_fa|Was the decision a false alarm?|logical|