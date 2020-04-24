
## API-Gateway Handler Template (JS Lambda Plugin)

### Presentation

The API-Gateway handler template provide integration with AWS API-Gateway Lambda Proxy context.
When triggering your lambda from API Gateway (with Proxy integration), API-Gateway passes a specific **event** object to your Lambda.
This template will generate a specific handler that will handle properly this type of event.
 
### Example (microgen.js)

    plugins: [
        '@js-lambda',
    ],
    ...
    packages: {
        mypackage: {
            type: 'js-lambda',
            handlers: {
                handler: {
                    type: 'apigateway',
                    vars: {
                        routes: {
                            'GET /users': 'user_user_find', 
                        },
                        errors: {
                            404: {code: 404, message: 'Resource Not Found'},
                            403: {code: 403, message: 'Access Denied'},
                        }
                    },
               },
           },
           microservices: {
               user: {
                   types: {
                       user: {
                           operations: {
                               find: {},
                           }
                       }
                   }
               }
           }
        }

### Configuration:

| Vars | Required | Example |
|------|----------|---------|
| routes | true   | see above in the example |
| errors | false   | see above in the example |

    vars: {
        routes: {
            '<HTTP_METHOD> <URI>': '<operation_name>',
            ...
        },
        errors: {
            <ERROR_CODE>: {code: <HTTP_TARGET_CODE>, message: 'Your Specific Message Here'},
            ...
        } 
    }