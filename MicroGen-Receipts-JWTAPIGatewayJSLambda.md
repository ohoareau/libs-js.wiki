## JWT Authentication in Api Gateway JS Lambda

### Environment Variables

| Name | Required | Default Value |
|---|---|---|
| JWT_TOKEN_DURATION | false | 3600 |
| JWT_REFRESH_TOKEN_DURATION | false | 7 * 24 * 3600 |
| JWT_SECRET | true | the-very-secret-secret |
| JWT_REFRESH_SECRET | true | the-very-secret-secret-number-2 |

### microgen.js

    plugins: [
        '@js-lambda',
    ],
    ...
    packages: {
        mypackage: {
            type: 'js-lambda',
            vars: {
                dependencies: {
                    jsonwebtoken: '^8.5.1',
                    ...
                }
            }
            handlers: {
                handler: {
                    type: 'apigateway',
                    vars: {
                        jwt: true,
                        routes: {
                            'POST /auth-tokens': 'user_user_createAuthToken',
                            'POST /refresh-tokens': 'user_user_refreshAuthToken',
                            ...
                        },
                    },
                },
            },
            microservices: {
                user: {
                    backends: ['@dynamoose', {type: 'service', name: '@auth'}],
                    types: {
                        user: {
                            attributes: {
                                id: '&:autoUuid',,
                                createdAt: ':createdAt',
                                updatedAt: ':updatedAt',
                                loggedAt: 'loggedAt',
                                email: '@email!',
                                password: 'password!',
                                firstName: 'firstName!',
                                lastName: 'lastName!',
                                ...
                            },
                            operations: {
                                create: {},
                                update: {},
                                find: {},
                                createAuthToken: {
                                    backend: '@auth',
                                    hooks: {
                                        populate: [{type: 'prepare-for-create-token'}],
                                        notify: [
                                            {
                                                type: '@operation',
                                                config: {
                                                    operation: 'user_user_update',
                                                    params: {
                                                        id: '{q{user.id}}',
                                                        data: {loggedAt: '[[now]]'},
                                                    },
                                                },
                                            },
                                        ],
                                    },
                                },
                                refreshAuthToken: {
                                    backend: '@auth',
                                    hooks: {
                                        populate: [{type: 'prepare-for-refresh-token'}],
                                    }
                                },
                            },
                        },
                   },
               },
           },
        }
    }
    
## hooks/prepare-for-create-token.js

    const caller = require('@ohoareau/microlib/lib/services/caller').default;
    
    module.exports = () => async query => {
        const {username, password} = (query.data) || {};
        const users = await caller.execute('user_user_find', {index: 'email', hashKey: username, fields: ['id', 'username', 'email', 'firstName', 'lastName', 'password', 'admin', 'status'], limit: 1}, `${__dirname}/../services/crud`);
        if (users && !!users.items && !!users.items.length) {
            query.user = users.items.shift();
            query.password = password;
            query.populate = ({id, username, email, firstName, lastName, admin = false}) => ({id, username, email, firstName, lastName, admin, permissions: [...(admin ? ['admin'] : []), 'user']});
        }
        return query;
    };

## hooks/prepare-for-refresh-token.js

    const caller = require('@ohoareau/microlib/lib/services/caller').default;
    
    module.exports = () => async query => {
        const {refreshToken} = (query.data) || {};
        query.refreshToken = refreshToken;
        query.fetch = async ({email}) => {
            const users = await caller.execute('user_user_find', {index: 'email', hashKey: email, fields: ['id', 'username', 'email', 'firstName', 'lastName', 'password', 'admin', 'status'], limit: 1}, `${__dirname}/../services/crud`);
            return (users && !!users.items && !!users.items.length) ? users.items.shift() : undefined;
        };
        query.populate = ({id, username, email, firstName, lastName, admin = false}) => ({id, username, email, firstName, lastName, admin, permissions: [...(admin ? ['admin'] : []), 'user']});
        return query;
    };