Currently Well Ping supports the following types of question (and answers):

- [`Slider`](#slider)
- [`ChoicesWithSingleAnswer` & `ChoicesWithMultipleAnswers`](#choiceswithsingleanswer--choiceswithmultipleanswers)
	- [`ChoicesWithSingleAnswer`](#choiceswithsingleanswer)
	- [`ChoicesWithMultipleAnswers`](#choiceswithmultipleanswers)
- [`YesNo`](#yesno)
- [`MultipleText`](#multipletext)
- [`HowLongAgo`](#howlongago)
- [`Branch`](#branch)
- [`BranchWithRelativeComparison`](#branchwithrelativecomparison)

## `Slider`
A slider with value from 0 to 100, with the leftmost side labeled `slider[0]` and the rightmost side labeled `slider[1]`. The default value on the slider is `defaultValue` (or 50 if not set). If `defaultValueFromQuestionId` is set to another `QuestionId`, the default value will be set to the answer value from that question (if the user did not answer that question, the `defaultValue` (or 50 if not set) of that question will be used). If `defaultValue` and `defaultValueFromQuestionId` are both set, `defaultValue` is ignored (but `defaultValue` will be used if another question references this question as `defaultValueFromQuestionId`).

- Question type ref: `interface SliderQuestion`
- Answer type ref: `interface SliderAnswer`

Question example:
```json
"Feel_Ideal": {
	"id": "Feel_Ideal",
	"type": "slider",
	"question": "The current value on the slider bar is your previous response about how you currently feel. Please use the slider bar to indicate how you WOULD LIKE to feel.",
	"slider": ["extremely negative", "extremely positive"],
	"defaultValueFromQuestionId": "Feel_Current",
	"next": "Stressor"
}
```

Answer example:
```json
"Feel_Ideal": {
	"data": 82,
	"id": "Feel_Ideal",
	"lastUpdateDate": "2020-06-21T18:01:01.159Z",
	"nextWithoutOption": false,
	"preferNotToAnswer": false,
	"type": "slider"
}
```

## `ChoicesWithSingleAnswer` & `ChoicesWithMultipleAnswers`
A multiple choice question with `choices` (`{ key: string; value: string }[]`) that displays a list of choices (where `key` is a string that represents the ID of a particular choice, and `value` is a string that displays on the screen for that choice).

For `ChoicesWithSingleAnswer`, the user can only select one answer. For `ChoicesWithMultipleAnswers`, the user can select multiple answers.

If `randomizeChoicesOrder` is set to true, the order of the choices will be randomized. If `randomizeExceptForChoiceIds` (an array of choice IDs) is also set, the randomization process will exclude choices with ID listed in `randomizeExceptForChoiceIds`, and these choices will always be placed at the bottom in the order in `choices`, after all other randomized choices.

If `specialCasesStartId` (`{ choiceId: questionId }`) is present, when the user selects a particular `choiceId`, they will go to the specific `questionId` next (instead of the question's `next`). Notice that `choiceId` can also be `"_pna"`, in which case the user will go to the specific `questionId` next if they prefer not to answer this question.

### `ChoicesWithSingleAnswer`
- Question type ref: `interface ChoicesWithSingleAnswerQuestion`
- Answer type ref: `interface ChoicesWithSingleAnswerAnswer`

Question example:
```jsonc
"Stressor": {
	"id": "Stressor",
	"type": "choicesWithSingleAnswer",
	"question": "Which of the following best categorizes the PRIMARY stress you are experiencing?",
	"choices": [
		{ "key": "academic", "value": "Academic" },
		{ "key": "social", "value": "Social/relationship" },
		{ "key": "mental", "value": "Mental health" },
		{ "key": "physical", "value": "Physical health" },
		{ "key": "financial", "value": "Financial" },
		{ "key": "noStress", "value": "Not experiencing stress" },
		{ "key": "other", "value": "Other" }
	],
	"specialCasesStartId": {
		// If the user selects `"noStress"` or prefers not to answer, they will go the the question with ID `"Act"` next (instead of `"StressorCope"`).
		"noStress": "Act",
		"_pna": "Act"
	},
	"randomizeChoicesOrder": true,
	"randomizeExceptForChoiceIds": ["noStress", "other"],
	"next": "StressorCope"
}
```

Answer example:
```json
"Stressor": {
	"data": "no_stress",
	"id": "Stressor",
	"lastUpdateDate": "2020-06-21T18:02:02.159Z",
	"nextWithoutOption": false,
	"preferNotToAnswer": false,
	"type": "choicesWithSingleAnswer"
}
```

### `ChoicesWithMultipleAnswers`
- Question type ref: `interface ChoicesWithMultipleAnswersQuestion`
- Answer type ref: `interface ChoicesWithMultipleAnswersAnswer`

Question example:
```json
"StressorCope": {
	"id": "StressorCope",
	"type": "choicesWithMultipleAnswers",
	"question": "Which of the following have you done in response your {PREV:Stressor} stress? Please select all that apply.",
	"choices": [
		{ "key": "think", "value": "I thought extensively about the causes / consequences" },
		{ "key": "noThink", "value": "I tried not to think about it" },
		{ "key": "brightSide", "value": "I thought about the bright side" },
		{ "key": "improve", "value": "I thought about how to improve the situation" },
		{ "key": "other", "value": "Other" }
	],
	"randomizeChoicesOrder": true,
	"randomizeExceptForChoiceIds": ["other"],
	"next": "StressorDisclosure"
}
```

Answer example:
```json
"StressorCope": {
	"data": {
		"brightSide": false,
		"improve": true,
		"noThink": false,
		"other": false,
		"think": true
	},
	"id": "StressorCope",
	"lastUpdateDate": "2020-06-21T18:03:01.159Z",
	"nextWithoutOption": false,
	"preferNotToAnswer": false,
	"type": "choicesWithMultipleAnswers"
}
```

## `YesNo`
A yes/no question where the user goes to the question with ID `branchStartId.yes` if they select yes and goes to the question with ID `branchStartId.no` if they select no (or if they prefer not to answer/does not select a choice). After the sub-questions are completed, the user will then go to the question with ID `next`.

If `addFollowupStream.yes` is set, when the user answer yes to the current question, a followup stream with stream name `addFollowupStream.yes` will after 3 days and 7 days replace the original stream (unless the stream is in the study info's `streamsNotReplacedByFollowupStream` array).

- Question type ref: `interface YesNoQuestion`
- Answer type ref: `interface YesNoAnswer`

Question example:
```json
"SocInteraction": {
	"id": "SocInteraction",
	"type": "yesNo",
	"question": "In the past hour, did you interact with anyone?",
	"branchStartId": {
		"yes": "SocInteraction_Relationships",
		"no": null
	},
	"next": "StressDurationNum"
}
```

Answer example:
```json
"SocInteraction": {
	"data": true,
	"id": "SocInteraction",
	"lastUpdateDate": "2020-06-21T18:04:01.159Z",
	"nextWithoutOption": false,
	"preferNotToAnswer": false,
	"type": "yesNo"
}
```

## `MultipleText`
A question where the user can enter text in `max` text fields. If `maxMinus` is set, only ``max - "the answer value from the question with ID `maxMinus`"`` text fields will be shown. If `placeholder` is set, each textfield has the placeholder `placeholder`.

For each text field, the value will be stored with an ID `eachId`. The ``"[__`indexName`__]"`` part of the `eachId` will be replaced by an index.

> For example, if `eachId` is `"User[__INDEX__]Name"`, `eachId` is `"INDEX"`, and the user enters two values, then the `"data"` field in the answer data will look like this: (See "Question example" and "Answer example" below for more examples)
>
> ```json
> "data": {
> 	"count": 2,
> 	"values": {
> 		"User1Name": "Alice",
> 		"User2Name": "Bob"
> 	}
> }
> ```

If `choices` (`"NAMES"` or `{ key: string; value: string }[]`) is set, a dropdown menu containing suggested values based on what has been entered so far will be shown to user (`id` here is for internally usages, and only `value` appears on screen and in the answer data).

If `choices` is set and `forceChoice` is `true`, then the user will not be allowed to enter values other than those from the list. If `choices` is not set, `forceChoice` is ignored.

If `repeatedItemStartId` is set, for each text field that is non-empty, the user will go to `repeatedItemStartId` and continues until a question's `next` is `null`, and then goes back to `repeatedItemStartId` again. For example, if there are three text fields with values, then the user will cycle through questions started with the question with ID `repeatedItemStartId` three times. After that, the user will go to the question with ID `next`.

If `repeatedItemStartId` is set, `variableName` could also be set. In all repeated questions that the user go through (from `repeatedItemStartId`), the ``"[__`indexName`__]"`` and ``"[__`variableName`__]"`` in these questions' content (e.g., question string, question ID, slider label, etc. - If you find that text is not replaced when they should be, contact the developer) will be replaced by this cycle's index and the corresponding actual value the user entered respectively.

> For example, if we have have questions like this:
> - `"question_a"` (`MultipleText`) titled `"What phones do you own?"` with `max = 3`, `repeatedItemStartId = "question_x1_[__NUM__]"`, `next = "question_b"`, `indexName = "NUM"`, `variableName = "VAR"`.
> - `"question_x1_[__NUM__]"` (`YesNo`) titled `"Do you like using [__VAR__]?"` with `next = "question_x2"`
> - `"question_x2_[__NUM__]"` (`Slider`) titled `"How would you rate your [__VAR__] on a scale of 0-100?"` with `next = null`
> - `"question_b"` (`ChoicesWithMultipleAnswers`) titled `"What are some of brands you heard of?"` with `next = null`
>
> Then, if the user entered "iPhone X" and "HUAWEI P40" in `"question_a"`, they will then receive the following questions (in order):
> 1. "Do you like using iPhone X?" (with ID `"question_x1_1"` in the answer data)
> 2. "How would you rate your iPhone X on a scale of 0-100?" (with ID `"question_x2_1"` in the answer data)
> 3. "Do you like using HUAWEI P40?" (with ID `"question_x1_2"` in the answer data)
> 4. "How would you rate your HUAWEI P40 on a scale of 0-100?" (with ID `"question_x2_2"` in the answer data)
> 5. "What are some of brands you heard of?" (`"question_b"`)

If `fallbackItemStartId` is set, the user will go to the question with ID `fallbackItemStartId` if all text fields are empty, or if they prefer not to answer. If it is `null`, the user will go to `next` directly.

- Question type ref: `interface MultipleTextQuestion`
- Answer type ref: `interface MultipleTextAnswer`

Question example:
```json
"SocInteraction_Relationships": {
	"id": "SocInteraction_Relationships",
	"eachId": "Rel_[__INDEX__]",
	"type": "multipleText",
	"question": "How would you best describe your relationship to the people you had an interaction with?",
	"placeholder": "Select a category...",
	"choices": [
		{ "key": "friend", "value": "Friend" },
		{ "key": "coworker", "value": "Co-worker" },
		{ "key": "parent", "value": "Parent" },
		{ "key": "relative", "value": "Sibling / other relative" },
		{ "key": "partner", "value": "Significant other" },
		{ "key": "stranger", "value": "Stranger" },
		{ "key": "other", "value": "Other" }
	],
	"forceChoice": true,
	"max": 3,
	"variableName": "TARGET_CATEGORY",
	"indexName": "INDEX",
	"repeatedItemStartId": "SocInteraction_Relationships_[__INDEX__]_PlatformHow",
	"next": null
}
```

Answer example:
```json
"SocInteraction_Relationships": {
	"data": {
		"count": 2,
		"values": {
			"Rel_1": "Sibling / other relative",
			"Rel_2": "Significant other"
		}
	},
	"id": "SocInteraction_Relationships",
	"lastUpdateDate": "2020-06-21T18:05:01.159Z",
	"nextWithoutOption": false,
	"preferNotToAnswer": false,
	"type": "multipleText"
}
```

## `HowLongAgo`
A question that allows the user to select 1-10 hours/days/weeks/months.

- Question type ref: `interface HowLongAgoQuestion`
- Answer type ref: `interface HowLongAgoAnswer`

Question example:
```json
"StressDurationNum": {
	"id": "StressDurationNum",
	"type": "howLongAgo",
	"question": "How long ago did your {PREV:Stressor} stress first come about?",
	"next": "StressorCope"
}
```

Answer example:
```json
"StressDurationNum": {
	"data": [
		5,
		"months"
	],
	"id": "StressDurationNum",
	"lastUpdateDate": "2020-06-21T18:06:01.159Z",
	"nextWithoutOption": false,
	"preferNotToAnswer": false,
	"type": "howLongAgo"
}
```

## `Branch`
An internal (hidden) question that directs the user to different questions based on the comparison given `condition`. Notice that the `question` key is not used, and that this question will not appear in the answer data.

If `condition.questionId` (with type `condition.questionType` (currently only supports `MultipleText` (the count) and `ChoicesWithSingleAnswer`)) is `condition.compare` (currently only supports `"equal"`) to `condition.target`, then the user will go to `branchStartId.true`. Otherwise the user will go to `branchStartId.false`. After the sub-questions are completed (or if `branchStartId.true/false` is `null`), the user will then go to `next`.

- Question type ref: `interface BranchQuestion`
- Answer type ref: N/A

Question example:
```json
"SocInteraction_Relationships_[__INDEX__]_PlatformHow_Branch": {
	"type": "branch",
	"id": "SocInteraction_Relationships_[__INDEX__]_PlatformHow_Branch",
	"question": "INTERNAL USE ONLY - User will not see this",
	"condition": {
		"questionId": "SocInteraction_Relationships_[__INDEX__]_PlatformHow",
		"questionType": "choicesWithSingleAnswer",
		"compare": "equal",
		"target": "socialMedia"
	},
	"branchStartId": {
		"true": "SocInteraction_Relationships_[__INDEX__]_PlatformWhere",
		"false": null
	},
	"next": "SocInteraction_Relationships_[__INDEX__]_Motive"
}
```

## `BranchWithRelativeComparison`
An internal (hidden) question that directs the user to different questions based on the values of the `QuestionId`s in `branchStartId`. Notice that the `question` key is not used, and that this question will not appear in the answer data.

Currently the source questions must be `Slider`.

After the sub-questions are completed (or is `null`), the user will then go to `next`.

> For example, if `branchStartId` is set to the following, where `question_a`, `question_b`, `question_c`, and `question_d` are `Slider` questions:
> ```
>"branchStartId": {
>	"question_a": "question_followup_a",
>	"question_b": "question_followup_b",
>	"question_c": null,
>	"question_d": "question_followup_d"
>},
> ```
>
> Then the user will go to `question_followup_b` if they selected the highest value in `"question_b"` compared to what they selected in the other three questions.
>
> If there is a tie, currently there is no guarantee which question will be selected. (A TODO: item)

- Question type ref: `interface BranchWithRelativeComparisonQuestion`
- Answer type ref: N/A

Question example:
```json
"ComparisonBranch": {
	"type": "branchWithRelativeComparison",
	"id": "ComparisonBranch",
	"question": "INTERNAL USE ONLY - User will not see this",
	"branchStartId": {
		"WBStress": "StressorCat",
		"WBLonely": "LonelinessCope",
		"WBAnxious": "AnxietyCat"
	},
	"next": null
}
```
