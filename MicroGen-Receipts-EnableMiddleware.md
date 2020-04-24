## Enable Middleware(s)

### microgen.js

    plugins: [
        '@js-lambda',
    ],
    packages: {
        api: {
            type: 'js-lambda',
            microservices: {
                ...
                user: {
                    types: {
                        ...
                        user: {
                            operations: {
                                ...
                                create: {
                                    middlewares: ['@authorization']
                                    ...
                                },
                            }
                        },
                    }
                }
            }
        }
    }

