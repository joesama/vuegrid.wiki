# How to use

## Fields Columns Definition

Declare field required to be display as an array. 

`'field'` Name of the field or append attribute from eloquent model

`'title'` Description of the displayed data

`'style'` Styling you would like to use in columns

```php
		$columns = [
		   [ 'field' => 'name',
		   'title' => __('product.product').' '.__('global.name') ,
		   'style' => 'text-xs-left text-capitalize'],
		   [ 'field' => 'description',
		   'title' => __('product.product').' '.__('global.desc') ,
		   'style' => 'text-xs-left']
		];
```

## Init The Grid

```php
		$grid = new VueGrid;
```

## Set Grid Title

```php
		// Set tabel title 
		$grid->setTitle(__('product.product'));
```

## Register Columns To Grid
```php
		// Set the header & column field   
		$grid->setColumns($columns);
```

## Define Data Source Route

Define where vuegrid can retrieve source data using ajax request

```php
		// Set Data API URL
		$grid->apiUrl( route('product.api.list') );
```

Data Source can be preload for immediate display

```php
		// Preload data when page load : optional
		$grid->setModel($this->product->productListing($request));

```
Data Source Currently Strict To `Illuminate\Pagination\LengthAwarePaginator` Format

## On Page Filter

By default on page filtering are disabled. Initiate the function will automatically set to TRUE

```php
		// Display Search Input : optional
		$grid->autoFilter();
```

## Declare All Action Required

`'action'` Descriptions for action. 

`'delete'` Using this will init the delete action 

`'icons'` Choose Your icon to represent the action

`'url'` Where the action will go

`'key'` field id if data referring are needed

```php
		// Declare action available to data grid
		$grid->action([
		// define action taken for each row of data
		[ 'action' => trans('joesama/vuegrid::datagrid.buttons.edit') , // Action Description
		    'url' => '', // URL for action
		    'icons' => 'fas fa-pencil-alt', // Icon for action : optional
		    'key' => 'id'  ],
		[ 'action' => trans('joesama/vuegrid::datagrid.buttons.edit') , // Action Description
		    'url' => '', // URL for action
		    'icons' => 'fas fa-info', // Icon for action : optional
		    'key' => 'id'  ],  
		[ 'action' => trans('joesama/vuegrid::datagrid.buttons.edit') , // Action Description
		    'url' => '', // URL for action
		    // 'icons' => 'fas fa-info', // Icon for action : optional
		    'key' => 'id'  ],  
		[ 'delete' => trans('joesama/vuegrid::datagrid.buttons.edit') , // Action Description
		    'url' => route('product.api.delete'), // URL for action
		    // 'icons' => 'fa fa-search', // Icon for action : optional
		    'key' => 'id'  ], 
		]);

```

## Build The Table

```php
		// Build Vuegrid Table
		$table = $grid->build();
```


## Pass The Table To Your View

```php
		return view('component.product.list',compact('table'));

```