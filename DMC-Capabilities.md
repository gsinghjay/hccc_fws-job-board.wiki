I'll create comprehensive documentation about the Data Management Core (DMC) system based on the provided codebase.

# Data Management Core (DMC) Documentation

## Overview
The Data Management Core (DMC) is a powerful system developed by Modern Campus([1](https://support.moderncampus.com/cms/technical-reference/templates/advanced-page-types/index.html)) that enables developers to query XML data using PHP or C#. It provides robust functionality for filtering, sorting, pagination, and data transformation.

## Core Components

### 1. PHP Core Classes
Located in `_resources/dmc/php/_core/`:

- **class.dmc.php**: Main DMC engine
  - XML document handling
  - Result set management
  - Query processing
  - Data transformation


```3:15:_resources/dmc/php/_core/class.dmc.php
// 	header("Access-Control-Allow-Origin: *");

	class DMC {
		private $xml_docs = array();
		private $result_sets = array();
		private $data_folder = '/_resources/data/';
		
		public function __construct($data_folder = null){
			if($data_folder != null) $this->data_folder = $data_folder;
		}

		public function getResultSet($options){
			$options = $this->getOptions($options); // adds additional options from query string parameters and default options for options omitted.
```


- **aggregator.php**: Handles XML aggregation
- **aggregator-intranet.php**: Specialized version for intranet sites

### 2. XSL Templates
Located in `_resources/xsl/_dmc/_core/`:

- **functions.xsl**: Core DMC functions
- **variables.xsl**: Global DMC variables
- **snippets.xsl**: Reusable XSL components
- **xml-beautify.xsl**: XML formatting utilities

## Implemented Modules

### 1. Faculty Directory

```1:25:_resources/dmc/php/faculty.php
<?php

date_default_timezone_set('America/Los_Angeles');

error_reporting(E_ALL);
ini_set('display_errors', 1);



require_once('_core/class.dmc.php');

$facultyDMC = new FacultyDMC(); // optionally pass an alternate root relative path to data folder. Default is "/_resources/data/".

$email_domain = "hccc.edu";
$email_replacement = "HUDSONCOUNTYCOMMUNITYCOLLEGE";
$mailto_replacement = "SPECIAL_LINK";
$at_replacement = "FREE";

function encode_email($string)
{
	global $email_domain;
	global $email_replacement;
	global $mailto_replacement;
	global $at_replacement;

```


Features:
- Faculty profile management
- Department organization
- Contact information handling
- Email encoding for security

### 2. Course Management

```1:30:_resources/dmc/php/courses.php
<?php

date_default_timezone_set('America/Los_Angeles');
setlocale(LC_MONETARY, "en_US");

error_reporting( E_ALL );
ini_set('display_errors', 1);

require_once('_core/class.dmc.php');

$coursesDMC = new CoursesDMC(); // optionally pass an alternate root relative path to data folder. Default is "/_resources/data/".

if(str_replace('\\', '/', strtolower(__FILE__)) == str_replace('\\', '/', strtolower($_SERVER['SCRIPT_FILENAME'])) && isset($_GET['datasource']) && $_GET['datasource'] != ''){
	get_courses_dmc_output(array('endpoint' => true));
}

function get_courses_dmc_output($options){
	global $coursesDMC;
	return $coursesDMC->get_output($options);
}

class CoursesDMC {

	private $dmc;

	public function __construct($data_folder = null){
		$this->dmc = new DMC($data_folder);
	}

	public function get_output($options){
```


Capabilities:
- Course listing
- Program organization
- Schedule management
- Cart integration

### 3. Events System

```1:20:_resources/dmc/php/events.php
<?php

date_default_timezone_set('America/New_York');

// 	error_reporting( E_ALL );
// 	ini_set('display_errors', 1);

require_once('_core/class.dmc.php');

$eventsDMC = new EventsDMC(); // optionally pass an alternate root relative path to data folder. Default is "/_resources/data/".

if(str_replace('\\', '/', strtolower(__FILE__)) == str_replace('\\', '/', strtolower($_SERVER['SCRIPT_FILENAME'])) && isset($_GET['datasource']) && $_GET['datasource'] != ''){
	get_events_dmc_output(array('endpoint' => true));
}

function get_events_dmc_output($options){
	global $eventsDMC;
	return $eventsDMC->get_output($options);
}

```


Features:
- Event calendar management
- Date filtering
- Location handling
- Event categorization

### 4. News Management

```1:25:_resources/dmc/php/news.php
<?php

date_default_timezone_set('America/Los_Angeles');

error_reporting(E_ALL);
ini_set('display_errors', 1);

require_once('_core/class.dmc.php');

$newsDMC = new NewsDMC(); // optionally pass an alternate root relative path to data folder. Default is "/_resources/data/".

if (str_replace('\\', '/', strtolower(__FILE__)) == str_replace('\\', '/', strtolower($_SERVER['SCRIPT_FILENAME'])) && isset($_GET['datasource']) && $_GET['datasource'] != '') {
	get_news_dmc_output(array('endpoint' => true));
}

function get_news_dmc_output($options)
{
	global $newsDMC;
	return $newsDMC->get_output($options);
}

class NewsDMC
{

	private $dmc;
```


Capabilities:
- News article management
- Media handling
- Category organization
- RSS feed support

## Integration Methods

### 1. Webhook Integration
Located in `_resources/dmc/webhook/`:
- Supports real-time updates
- Configurable triggers
- Multi-site support

### 2. XSL Transformations
The system includes specialized XSL templates for:
- Course data
- Faculty profiles
- Events
- News articles
- Testimonials

## Key Features

1. **Data Filtering**

```45:60:_resources/dmc/php/_core/class.dmc.php
				if($xml === false){
					if($options['endpoint'] == true) echo 'Failed to load XML document from "' . $xml_path . '" <br />Please verify the path is correct and try again.';
					return;
				}
				
			}
			
			$result_set['internal']['root_node'] = $xml->getName();
			$result_set['internal']['namespaces'] = $xml->getNamespaces(true);
			$result_set['internal']['endpoint'] = $options['endpoint']; // endpoint option moved to internal array.
			
			$result_set['items'] = $xml->xpath($xpath);
			$result_set['meta']['total'] = count($result_set['items']);
			
			$this->result_sets[$key] = $result_set;
			//echo '<!-- result_set created cache: '.$key.' -->';
```


2. **Pagination Support**

```171:190:_resources/dmc/php/generic.php
			$result = '';
			
			if(!isset($resultSet['meta']['pagination'])) return $result;
			
			$totalPages = $resultSet['meta']['pagination']['page_count'];
			$page = $resultSet['meta']['pagination']['current_page'];

			if($totalPages < 2) return ''; // only return the pagination if there are more than 1 page.

			$previousPage = $page - 1;
			$nextPage = $page + 1;

			$query_string = $_SERVER['QUERY_STRING'];

			$result .= '<ul class="pagination pagination-lg pull-right">';
			if($previousPage > 0){
				$result .= '	<li><a href="?' . $this->dmc->updateQuerystringParameter($query_string, 'page', $previousPage) . '">« <span class="sr-only">Previous</span></a></li>';
			}

			for ($i = 1; $i <= $totalPages; $i++) {
```


3. **Date Handling**

```367:380:_resources/dmc/php/events.php
		$result .= '<input type="hidden" name="sort" value="'.$resultSet['meta']['options']['sort'].'" />';
		$result .= '<input type="hidden" name="page" value="1" />';

		return $result;
	}

	private function render_pagination($resultSet){
		$result = '';

		if(!isset($resultSet['meta']['pagination'])) return $result;

		$totalPages = $resultSet['meta']['pagination']['page_count'];
		$page = $resultSet['meta']['pagination']['current_page'];
		if($totalPages < 2) return ''; // only return the pagination if there are more than 1 page.
```


4. **Media Management**

```234:250:_resources/dmc/php/news.php

```


## Best Practices

1. **Error Handling**
- Implement try-catch blocks
- Log significant operations
- Validate input data

2. **Cache Management**
- Use result set caching
- Implement cache invalidation
- Monitor cache size

3. **Security**
- Sanitize input
- Encode sensitive data
- Implement access controls

## Integration Example

```php
require_once('_core/class.dmc.php');

$dmc = new DMC();
$options = array(
    'datasource' => 'faculty',
    'filter' => 'department="Computer Science"',
    'sort' => 'lastName ASC',
    'page' => 1,
    'per_page' => 10
);

$resultSet = $dmc->getResultSet($options);
```

This documentation provides an overview of the DMC system's capabilities and implementation details. For specific use cases or additional functionality, refer to the individual module documentation and code examples.
