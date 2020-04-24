## API Gateway JS Lambda

### microgen.js

    packages: {
        ...
        api: {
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