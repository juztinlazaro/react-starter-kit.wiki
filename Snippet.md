```
	"Reducer request": {
		"prefix": "rr",
		"body": [
			"[ACTION.getBlogSuccess]: (state, action) => ({",
			"...state,",
			"blogs: action.payload,",
			"loading: false,",
			"}),",
			"[ACTION.getBlogLoading]: (state, action) => ({",
			"...state,",
			"loading: true,",
			"}),",
			"[ACTION.getBlogError]: (state, action) => ({",
			"...state,",
			"error: action.payload,",
			"loading: false,",
			"}),",
			"[ACTION.getBlogCancel]: (state, action) => ({",
			"...state,",
			"loading: false,",
			"}),",
		],
		"description": "Reducer request template"
	},
	"Action creator": {
		"prefix": "ac",
		"body": [
			"export const getBlogEpic = createAction(TYPES.GET_BLOG_EPIC);",
			"export const getBlogLoading = createAction(TYPES.GET_BLOG_LOADING);",
			"export const getBlogSuccess = createAction(TYPES.GET_BLOG_SUCCESS);",
			"export const getBlogError = createAction(TYPES.GET_BLOG_ERROR);",
			"export const getBlogCancel = createAction(TYPES.GET_BLOG_CANCEL);"
		],
		"description": "action creator template"
	},
	"Action types": {
		"prefix": "at",
		"body": [
			"export const GET_BLOG_EPIC = 'GET_BLOG_EPIC';",
			"export const GET_BLOG_LOADING = 'GET_BLOG_LOADING';",
			"export const GET_BLOG_SUCCESS = 'GET_BLOG_SUCCESS';",
			"export const GET_BLOG_ERROR = 'GET_BLOG_ERROR';",
			"export const GET_BLOG_CANCEL = 'GET_BLOG_CANCEL';",
		],
		"description": "action type template"
	},
	"action epic": {
		"prefix": "ae",
		"body": [
			"const postBlogUrl = 'https://jsonplaceholder.typicode.com/posts';",
			"export const postBlogEpic = action$ =>",
			"action$.ofType(TYPES.POST_BLOG_EPIC).switchMap(() => {",
			"const loading = of(ACTION.postBlogLoading());",
			"const success = ACTION.postBlogSuccess;",
			"const cancel = action$.ofType(TYPES.POST_BLOG_CANCEL);",
			"const error = ACTION.postBlogError;",
			"const formBody = JSON.stringify({",
			"title: 'foo',",
			"body: 'bar',",
			"userId: 1,",
			"});",
			"return concat(",
			"loading,",
			"postRequest(postBlogUrl, formBody, headers, success, cancel, error),",
			");",
			"});",
		],
		"description": "action epic template"
	},
}
```