# Liquid Transform for Logic App Standard Tier
### Setup
1. [MS Doc to setup logic App and run locally.](https://learn.microsoft.com/en-us/azure/logic-apps/create-standard-workflows-visual-studio-code)
2. [When the setup fails.](https://mikestephenson.me/2025/07/12/i-keep-setting-up-logic-apps-incorrectly/)
3. [When Triggering fails](https://stackoverflow.com/questions/79186088/azure-logic-app-local-debugging-getting-directapiauthorizationrequired-error)

#### Video Reference
1. [Creating Logic App](https://www.youtube.com/watch?v=7bThSU0F9vM&list=PLm0VCJgNxnpf3hdvhAqTtk9BF8p2K6oxF&index=21)
2. [Testing Liquid Template](https://www.youtube.com/watch?v=iGbYceu5PAU&list=PLm0VCJgNxnpf3hdvhAqTtk9BF8p2K6oxF&index=21)
3. [Json to Json Transform](https://www.youtube.com/watch?v=rrrgVmDtf8k&list=PLm0VCJgNxnpf3hdvhAqTtk9BF8p2K6oxF&index=22)

## Liquid Templaates in logic App

[Article Reference](https://www.c-sharpcorner.com/article/liquid-templates-in-logic-apps/)

Input Json =
```
{
    "FirstName": "Kamlesh",
    "LastName": "Kumar",
    "Company": "Microsoft",
    "department": "Interface Technology",
    "Work": [
        {
            "skil": "BizTalk Server",
            "Mark": 95
        },
        {
            "skil": "Logic Apps",
            "Mark": 95
        },
        {
            "skil": "Azure",
            "Mark": 85
        },
        {
            "skil": "OMS",
            "Mark": 80
        },
        {
            "skil": "Share Points",
            "Mark": 70
        },
        {
            "skil": "C Sharp",
            "Mark": 95
        },
        {
            "skil": "SQL Server",
            "Mark": 95
        }
    ]
}

```

Liquid Template = 
```
{     
   "Employee Name" : "{{ content.FirstName }} {{ content.LastName }}",  
   "Company Name" : "{{ content.Company }}",  
   "Date Of Joining" : "{{ "now" | Date: "MM/dd/yyyy" }}",  
   "Department" : "{{ content.department }}",  
   "Technology" : "{{ content.Work | Size }}",  
   "Skills" : [     
      {% for Skill in content.Work %}        
      {            
         "Name" : "{{ Skill.skil }}",   
         "Marks" : {{ Skill.Mark }}        
      },     
      {% endfor %}     
   ]  
}  
```
Output Json =
```
{
	"Employee Name": "Kamlesh Kumar",
	"Company Name": "Microsoft",
	"Date Of Joining": "10-01-2025",
	"Department": "Interface Technology",
	"Technology": "7",
	"Skills": [
		{
			"Name": "BizTalk Server",
			"Marks": 95
		},
		{
			"Name": "Logic Apps",
			"Marks": 95
		},
		{
			"Name": "Azure",
			"Marks": 85
		},
		{
			"Name": "OMS",
			"Marks": 80
		},
		{
			"Name": "Share Points",
			"Marks": 70
		},
		{
			"Name": "C Sharp",
			"Marks": 95
		},
		{
			"Name": "SQL Server",
			"Marks": 95
		}
	]
}
```

### Step 1. Set the Map in the Logic App
<img width="1152" height="518" alt="image" src="https://github.com/user-attachments/assets/fac7df7b-9a5d-4965-be6b-384bbd58888b" />

### Step 2. Add Action Transform Json to Json 
If the action doesn't appear properly, restart the worspace by opening it's folder in vs code.
<img width="1474" height="636" alt="image-1" src="https://github.com/user-attachments/assets/fdbf817f-e7bb-43be-9a2a-a4b3d0fe0233" />

### Step 3. Run the app and Send the Request and get transformed JSON as response
To obtain request URL use the call back URL from Overview while keep the app running (Function URL from console doesn't work.)
<img width="1358" height="809" alt="image-2" src="https://github.com/user-attachments/assets/6a3d7762-fd24-4572-b84e-d1bd430a4a99" />

### Step 4. Keep the app running and check the Logs from Overview
<img width="1856" height="940" alt="image-3" src="https://github.com/user-attachments/assets/6087b965-90e0-426d-8200-853da0e595f5" />
<img width="1485" height="923" alt="image-4" src="https://github.com/user-attachments/assets/f6cc91fb-638c-4006-92e2-b5229452a51e" />

