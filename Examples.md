
## Sample Requests

more requests are coming soon..

### Test Request 

    NsApi.request({
        path: '*',
        method: "OPTIONS"
    })
    .then(response => console.log(response))
    .catch((err) => console.log(err));
    
### Find Customers Created in 2019 Using Suite Query Language 

	NsApi.request({
        path: 'query/v1/suiteql?limit=5',
        method: "POST",
        body: `{
			"q": 
            "SELECT id, companyName, email, dateCreated FROM customer WHERE dateCreated >= '01/01/2019' AND dateCreated < '01/01/2020'"
		}`
    })
    .then(response => console.log(response))
    .catch((err) => console.log(err));    
    
### Search Sales Order By OtherRefNum
    
    await NsApi.request({
        path: `record/v1/salesOrder?q=otherrefnum IS ${otherrefnum}`,
    })
    .then(response => console.log(response))
    .catch((err) => console.log(err));    
    