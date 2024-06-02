
The goal of this page is to document a proposed set of object designs for core internal objects within FFTrees. These objects should satisfy the following specifications:

*Goals*

* Create consistent naming conventions across objects within FFTrees
* Capture information at different levels of aggregation (i.e.; tree vs. node vs. case)
* Reduce information redundancy between objects (ideally none)
* Invite clarity on which object(s) should be used as inputs to core functions (e.g.; plot.FFTrees(), plot_tree(), predict.FFTrees())

*Anti-Goals*

* Breaking any current functionality

I anticipate that all of these objects will be created within `FFTrees()` and stored in the returned `FFTrees` object.

# Objects

|Object|Description|Resolution|Used in plot.FFTrees|Used in plot_tree|Used in predict.FFTrees()|
|:------|:-----------|:----|:---|:----|:----|
|definitions_tree|Definitions of tree(s) at the tree level of aggregation|Node|No|No|No|
|definitions_node|Definitions of tree(s) at the node level of aggregation|Node|Yes|Yes|Yes|
|outcomes_tree|Outcomes of fft decisions|Tree|Yes|No|No|
|outcomes_node|Outcomes of tree decisions |Node|Yes|Possibly|No|
|outcomes_cue|Outcomes of cue based decisions using chosen threshold |Cue|No|No|No|
|outcomes_threshold|Outcomes of cue based decisions across multiple thresholds|Threshold|No|No|No|
|params|Parameters used during tree training|Algorithm|No|No|No|
|metadata_training|Metadata about the training dataset|Algorithm|No|No|No|

## Definitions

Definitions of FFTs

### definitions_tree

Definition(s) of tree(s) at the tree level

Notes
* I'm not totally sure if this object is useful if we also have the `definitions_node` object below. I can't think of a use-case where you would want this object and not `definitions_node`. 

#### Example

|tree|in_words|n_nodes|n_cues|
|:----|:------|:-------|:----|
|1|If thal = [rd, fd] then decide Diseased. If cp != [a], then decide Healthy. If ca <= 0 then decided Healthy, otherwise decide Diseased|3|3|
|2|If thal != [rd, fd] then decide Healthy, otherwise decide Diseased|1|1|

#### Columns

|Column|Definition|Type|
|:----|:-----|:----|
|tree|The tree index|integer|
|in_words|The tree definition in words|character|
|n_nodes|The number of nodes in the tree|integer|
|n_cues|The number of cues used in the tree|integer|

### definitions_node
 
Definitions of tree(s) at the node level

#### Example

|tree|node|in_words|cue_class|cue_name|decision_direction|decision_threshold|decision_outcome|
|:----|:----|:----|:----|:----|:----|:----|:-----|
|1|1|If thal = [rd, fd] then decide Diseased|factor|thal|=|[rd, fd]|TRUE|
|1|2|If cp != [a], then decide Healthy|factor|cp|!=|[a]|FALSE|
|1|3|If ca <= 0 then decided Healthy, otherwise decide Diseased|numeric|ca|<|0|FALSE|
|2|1|...|...|...|...|...|
|2|2|...|...|...|...|...|

#### Columns 

|Column|Definition|Type|
|:----|:-----|:----|
|tree|The tree index|integer|
|node|The node index|integer|
|in_words|A description of the level 'in words'|integer|
|cue_class|The class of the cue at the level|character|
|cue_name|The name of the cue at the level|character|
|decision_direction|The direction of the decision for the current level| character|
|decision_threshold|The threshold for the decision at the current level|character|
|decision_outcome|The outcome of the decision at the current level|logical|

## Outcomes

Outcome information at different levels of aggregation.

### outcomes_tree

Outcomes at the tree level aggregated across all cases in the data (train or test)

#### Example

|tree|n_decide|n_hi|n_mi|n_cr|n_fa|n_correct|n_error|cost|p_correct|p_error|
|:----|:----|:----|:----|:----|:----|:----|:----|:-----|:-----|:----|
|1|30|8|2|12|8|20|10|10|.67|33|
|2|x|x|x|x|x|x|x|x|x|x|
|3|x|x|x|x|x|x|x|x|x|x|

#### Columns

|Column|Definition|Type|
|:----|:-----|:----|
|tree|The tree index|integer|
|n_decide|The number of cases decided by this tree|Integer|
|n_hi|The number of hits across all tree node|integer|
|n_mi|The number of misses across all node|integer|
|n_cr|The number of correct rejections across all tree node|integer|
|n_fa|The number of false alarms across all tree node|integer|
|n_correct|The number of total correct decisions at this node|integer|
|n_error|The number of error decisions across all tree nodes|integer|
|cost|The total cost across all decisions across all tree nodes|numeric|
|p_correct|The proportion of decisions that are correct across all tree nodes|integer|
|p_error|The proportion of decisions hat are errors across all tree nodes|integer|

#### Notes

* Consider not including variables that can be derived (such as n_correct and n_error) and allow the user / developer to add them as needed

#### Function

```
#' Create tree level outcomes by summarizing node level outcomes
#' @param outcomes_node tbl. A table of outcomes summarized at the node level
#' @return tbl. A tbl of tree level outcomes

create_outcomes_tree <- function(outcomes_node) {

outcomes_tree <- outcomes_node |>
  dplyr::group_by(tree) |>
   ... # Summarise node level outcomes to the tree level

return(outcomes_tree)

}
```

### outcomes_node

Outcomes at the node level across all cases decided at that node.

#### Example

|tree|node|n_decide|p_decide|n_hi|n_mi|n_cr|n_fa|n_correct|n_error|p_correct|p_error|cost|n_cum_decide|p_cum_decide|n_cum_hi|n_cum_mi|n_cum_cr|n_cum_fa|n_cum_correct|n_cum_error|p_cum_correct|p_cum_error|cost_cum|
|:----|:----|:----|:----|:----|:----|:----|:----|:----|:-----|:-----|:-----|:----|:----|:----|:----|:----|:----|:----|:-----|:-----|:-----|:-----|:-----|
|1|1|10|.10|8|2|NA|NA|8|2|.80|.2|4|
|1|2|5|.20|8|2|NA|NA|8|2|.80|.2|2|
|1|3|20|.10|8|2|NA|NA|8|2|.80|.2|4|
|2|1|x|x|x|x|x|x|x|x|x|x|4|
|2|2|x|x|x|x|x|x|x|x|x|x|6|
|2|3|x|x|x|x|x|x|x|x|x|x|10|

#### Columns

|Column|Definition|Type|
|:----|:-----|:----|
|tree|The tree index|integer|
|node|The node index within a tree|integer|
|n_decide|The number of cases decided at this level|Integer|
|p_decide|The proportion of all cases in the data decided at this level|numeric|
|n_hi|The number of hits at this node|integer|
|n_mi|The number of misses at this node|integer|
|n_cr|The number of correct rejections at this node|integer|
|n_fa|The number of false alarms at this node|integer|
|n_correct|The number of total correct decisions at this level|integer|
|n_error|The number of error decisions at this node|integer|
|p_correct|The proportion of decision at this node that are correct|numeric|
|p_error|The proportion of decision at this node that are errors|numeric|
|cost|The total cost across all decisions at this node|numeric|
|n_cum_decide|The cumulative number of decisions made up to and including this level|integer|
|p_cum_decide|The cumulative proportion of decisions made up to and including this level|integer|
|n_cum_hi|The cumulative number of hits up to and including this node|integer|
|n_cum_mi|The cumulative number of misses up to and including  this node|integer|
|n_cum_cr|The cumulative number of correct rejections up to and including node node|integer|
|n_cum_fa|The cumulative number of false alarms up to and including  this level|integer|
|n_cum_correct|The cumulative number of total correct decisions up to and including this node|integer|
|n_cum_error|The cumulative number of error decisions up to and including  this node|integer|
|p_cum_correct|The cumulative proportion of decision up to and including  this node that are correct|integer|
|p_cum_error|The cumulative proportion of decision up to and including  this node that are errors|integer|
|cost_cum|The cumulative total cost across all decisions up to and including this node|numeric|## ## 

#### Function

```
# 'Create outcomes at the node level by summarizing case level outcomes.
#' @param outcomes_case tbl. A table of outcomes summarized at the case level
#' @return tbl. A tbl of node level outcomes

create_outcomes_node <- function(outcomes_case) {

outcomes_node <- outcomes_case |>
  dplyr::group_by(tree, node) |>
   ... # Summarise case level outcomes to the tree:node level

return(outcomes_node)

}
```
### outcomes_case

Decisions and outcomes made at the case level 

#### Example

|tree|case|truth|decision|decision_node|decision_cue|is_correct|is_hi|is_mi|is_cr|is_fa|cost|
|:---|:---|:----|:--------------|:-------------|:----|:---------|:-------|:----|:----|:----|:----|
|1|1|TRUE|TRUE|1|"sex"|TRUE|TRUE|FALSE|FALSE|1|
|1|2|TRUE|FALSE|2|"age"|FALSE|FALSE|TRUE|FALSE|1|

#### Columns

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

### outcomes_cue

Cue accuracy statistics using best fitting threshold for that cue

#### Example

#### Columns

|Column|Definition|Type|
|:----|:-----|:----|
|cue|The cue|character|
|class|The cue class|character|
|threshold|||
|direction|||
|n_decide|||
|n_hi|||
|n_fa|||
|n_mi|||
|n_cr|||
|sens|||
|spec|||
|ppv|||
|npv|||
|acc|||
|bacc|||
|wacc|||
|dprime|||
|cost|||

#### Function

```
# 'Create outcomes at the cue level by summarizing threshold level outcomes.
#' @param outcomes_threshold tbl. A table of outcomes summarized at the threshold level
#' @return tbl. A tbl of node level outcomes

create_outcomes_cue <- function(outcomes_threshold) {

outcomes_cue <- outcomes_threshold |>
  dplyr::group_by(cue) |>
   ... # Summarise case level outcomes to the cue level

return(outcomes_cue)

}

```

### outcomes_threshold

Cue accuracy statistics for a specific threshold

#### Example

#### Columns

* Same as columns for `outcomes_cue`

#### Function

## Params

### params_algorithm

List of all algorithm training parameters

* algorithm
* goal
* goal.chase
* goal.threshold
* max.levels
* numthresh.method
* numthresh.n
* repeat.cues
* stopping.rule
* stopping.par
* sens.w
* cost.outcomes
* cost.cues
* my.goal
* my.goal.fun
* my.tree

## params_labels

* main
* decision.labels

## params_developer

* quiet

## Metadata

### metadata_training

List of training metadata

* criterion_name
* cue_names
* formula

# Usage

## FFTrees()

```
FFTrees <- function(data_train, ...) {

# Argument assertions and handling
# ...

# Grid search over outcomes and thresholds
outcomes_threshold <- create_outcomes_threshold(data_train, ...)

# Determine outcomes at cue level
outcomes_cue <- create_outcomes_cute(outcomes_threshold, ...)

# Create tree definitions at the node level based on outcomes_cue
definitions_node <- create_definitions_node(outcomes_cue, ...)

# Create tree definitions at tree level based on definitions_node
definitions_tree <- create_definitions_tree(definitions_node, ...)

outcomes_tree_training <- create_outcomes_tree(data = data.train,
definitions = definitions_tree)

if (!is.null(data.test)) {
outcomes_tree_test <- create_outcomes_tree(data = data.test,
definitions = definitions_tree)

} else {

outcomes_tree_test <- NULL

}

# Create an FFTrees object
out <- create_fftrees(
definitions_tree,
definitions_node,
outcomes_cue,
outcomes_threshold,
outcomes_tree_test,
outcomes_tree_train
)

return(out)

}

```