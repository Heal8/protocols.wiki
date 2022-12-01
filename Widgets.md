# Protocol widgets

Common attributes for all widgets:
- **data-component-id** - the id of the used component
- **data-start-button** - when _true_, a separate element / widget inside this widget's html should be marked as **data-action="start"** (the element that triggers the start action)

## protocolform
A widget used to start one / one of several medical forms.

For example:
```pug
div(data-role="protocolform" data-component-id="myform") Click to start
```

### Here is how you can define a form in the `meta.json` file

```json
"forms": [
    {
        "id": "default",
        "languages": [
            "en"
        ],
        "formName": "Main title goes here",
        "patientDetails": {
            "skip": true
        },
        "questions": [
            {
                "id": "birthDate",
                "q": "Birthday",
                "type": "form_select_date"
            },
            {
                "id": "hasTemperature",
                "q": "Do you have temperature?",
                "type": "yes_no",
                "choices": [
                    {
                        "text": "Yes",
                        "id": "Yes"
                    },
                    {
                        "text": "No, not at the moment.",
                        "id": "No"
                    }
                ]
            },
            {
                "id": "firstSimptoms",
                "q": "When have you felt sick",
                "type": "singlechoice",
                "choices": [
                    {
                        "text": "Yesterday",
                        "id": "yesterday"
                    },
                    {
                        "text": "Today",
                        "id": "today"
                    },
                    {
                        "text": "Two days ago",
                        "id": "2daysago"
                    }
                ]
            },
            {
                "id": "conditionalQuestion",
                "condition": {
                    "id": "firstSimptoms",
                    "eq": "yesterday"
                },
                "q": "Do you have any other simptoms since yesterday?",
                "type": "singlechoice",
                "choices": [
                    {
                        "text": "Answer 1",
                        "id": "answer1id"
                    },
                    {
                        "text": "Answer 2",
                        "id": "answer2id"
                    }
                ]
            }
        ]
    }
]
```

Here is a list of all supported types:
```
freetext, multichoice, singlechoice, select_doctor, select_value, form_file_upload, form_select_date, select_from_range, signature
	"forms": [
		{
			"id": "default",
			"languages": [
				"en"
			],
			"formName": "Main title goes here",
			"patientDetails": {
				"skip": true
			},
			"questions": [
				{
					"id": "birthDate",
					"q": "Birthday",
					"type": "form_select_date"
				},
				{
					"id": "hasTemperature",
					"q": "Do you have temperature?",
					"type": "yes_no",
					"choices": [
						{
							"text": "Yes",
							"id": "Yes"
						},
						{
							"text": "No, not at the moment.",
							"id": "No"
						}
					]
				},
				{
					"id": "firstSimptoms",
					"q": "When have you felt sick",
					"type": "singlechoice",
					"choices": [
						{
							"text": "Yesterday",
							"id": "yesterday"
						},
						{
							"text": "Today",
							"id": "today"
						},
						{
							"text": "Two days ago",
							"id": "2daysago"
						}
					]
				},
				{
					"id": "conditionalQuestion",
					"condition": {
						"id": "firstSimptoms",
						"eq": "yesterday"
					},
					"q": "Do you have any other simptoms since yesterday?",
					"type": "singlechoice",
					"choices": [
						{
							"text": "Answer 1",
							"id": "answer1id"
						},
						{
							"text": "Answer 2",
							"id": "answer2id"
						}
					]
				}
			]
		}
	]
```

## protocolpages
A widget used to show a separate view or a sequence of views.

Specific attributes for this widget:
- **data-pages** - marks the holder of the elements which are used as pages / views
- **data-action** - could be set to **next** or **finish**. Marks the element that shows the next page / view or the element that closes the nested pages
- **data-close-on-back** - boolean property specifying whether the back button should take the user to the protocol's home page or to the previous page

e.g.

```pug
div(data-role="protocolpages" data-component-id="mypages" data-start-button="true")
    div(data-action="start") Start
    div(data-pages="true")
        div
            div Page 1
            a(data-role="button" data-action="next") Page 2
        div
            div Page 2
            a(data-role="button" data-action="finish") Finish
```

## protocolproviders

A widget used to display the providers (doctors / specialists) associated with this protocol. Additional filters could be applied.

# Kendo UI widgets

Kendu UI widgets that could be typically used in a protocol are: [Button](https://docs.telerik.com/kendo-ui/controls/hybrid/button/button), [ListView](https://docs.telerik.com/kendo-ui/controls/hybrid/listview/overview)