## Override Dynamoose Table Name

### microgen.js

    plugins: [
        '@js-lambda',
    ],
    packages: {
        ...
        api: {
            type: 'js-lambda',
            ...
            microservices: {
                ...
                user: {
                    types: {
                        ...
                        user: {
                            backends: [
                                {type: 'backend', name: 'dynamoose', realName: '@dynamoose', tableName: 'MyUserTable'},
                            ],
                            ...
                        },
                    }
                }
            }
        }
    }

