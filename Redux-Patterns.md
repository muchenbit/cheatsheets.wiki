### Please use this as a guide for writing your redux actions.

```
Redux Pattern:

/* actionTypes
 **********************************/
export const GET_ITEMS_START = 'GET_ITEMS_START';
export const GET_ITEMS_SUCCESS = 'GET_ITEMS_SUCCESS';
export const GET_ITEMS_FAIL = 'GET_ITEMS_FAIL';

/* actions
 **********************************/
import * as actionTypes

const getItemsStart = () => {
	return {
		type: actionTypes.GET_ITEMS_START
	}
}

const getItemsSuccess = (items) => {
	return {
		type: actionTypes.GET_ITEMS_SUCCESS,
		items: items
	}
}

const getItemsFail = (error) => {
	return {
		type: actionTypes.GET_ITEMS_FAIL,
		error: error
	}
}

export const getItems = (params...) => {
	return (dispatch) => {
		dispatch(getItemsStart());
		axios.get('/items', {
			params: {
				key: value
			}
		})
		.then((response) =>{
			dispatch(getItemsSuccess(response.data.data));
		})
		.catch((error) => {
			dispatch(getItemsFail(error.response.message));
		});
	}
}


/* reducer
 **********************************/

import * as actionTypes

const initialState = {
	items: [],
	loading: false,
	error: null
}

const reducer = (state = initialState, action) => {
	switch(action.type) {
		case actionTypes.GET_ITEMS_START:
			return getItemsStart(state, action);
		case actionTypes.GET_ITEMS_SUCCESS:
			return getItemsSuccess(state, action);
		case actionTypes.GET_ITEMS_FAIL:
			return getItemsFail(state, action);
		default:
			return state;
	}
}

const getItemsStart = (state, action) => {
	return {
		...state,
		loading: true,
		error: null
	}
}

const getItemsSuccess = (state, action) => {
	return {
		...state,
		loading: false,
		items: action.items
	}
}

const getItemsFail = (state, action) => {
	return {
		...state,
		loading: false,
		error: action.error
	}
}

export default reducer;
```