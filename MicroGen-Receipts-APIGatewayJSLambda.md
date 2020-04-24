## API Gateway JS Lambda

### microgen.js

    plugins: [
        '@js-lambda',
    ],
    packages: {
        ...
        api: {
            type: 'js-lambda',
            ...
            handlers: {
                handler: {
                    type: 'apigateway',
                    vars: {
                        routes: {
                            'GET /user': 'user_user_getCurrent',
                            'DELETE /posts': 'post_post_delete',
                        }
                    }
                }
            }
        }
    }