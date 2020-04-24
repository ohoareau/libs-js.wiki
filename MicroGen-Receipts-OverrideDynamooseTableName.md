## Override Dynamoose Table Name

### microgen.js

    packages: {
        ...
        api: {
            ...
            microservices: {
                ...
                user: {
                    types: {
                        ...
                        user: {
                            backends: [
                                {type: 'backend', name: 'backend', realName: '@dynamoose', tableName: 'MyUserTable'},
                            ],
                            ...
                        },
                    }
                }
            }
        }
    }

