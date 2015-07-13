# Table of Contents
* [Overview](#overview)
* [Code Overview](#code-overview)
  * [chathost.html](#chathosthtml)
    * [Overview](#overview-1)
    * [Populating Links](#populating-links)
    * [Initiating Recursive Labs Sessions](#initiating-recursive-labs-sessions)
    * [Sending a Link to Chat](#sending-a-link-to-chat)
  * [config.js](#configjs)
  * [landing.html](#landinghtml)

# Overview

The integration comes with an example of how to integrate Recursive Labs into your web chat interface. This example uses the ININ Web Chat example _Bypass Login Form_.

[[img/chat1.png]]

The screenshot above shows the contents of chathost.html, which contains the Recursive Labs content and an iframe to host the chat. The iframe in the example is pointed to the _Bypass Login Form_ chat example, but would point to the production chat interface in a production environment. Alternatively, the Recursive Labs JavaScript can be migrated into a custom chat page to remove the dependency on iframes.

# Code Overview

## chathost.html

### Overview

* This file is the primary entry point for starting a chat
* If the querystring parameter _chatUsername_ is supplied, the chat will be auto-started with the guest's name being the passsed in username
* The available links are displayed on the right-hand side in lists for links that will host for the customer and view for the agent (under _Show an agent_), and links that will host for the agent and view for the customer (under _Get a guided tour_). These links are displayed using some HTML, CSS, and jQuery. The descriptions for the links are collapsed by default and will slide open (jQuery) when the customer hovers over them. 

### Populating Links

The in-page JavaScript uses the variables set in _scripts/config.js_ to populate the menu options. The options are modified by editing _scripts/config.js_ only. The _populateMenuOptions_ function shown below uses JavaScript and jQuery to inject HTML based on the contents of the configuration.

	function populateMenuOptions(listElement, options, invocationFunctionName) {
		$.each(options, function (index, value){
			// Generate element ID
			globalListIndex++;
			var elementId = 'hoverListItem' + globalListIndex;

			// Add item to list
			listElement.append('<li id="' + elementId + '"><a href="#" alt="' + value.description + '" onclick="' + invocationFunctionName + '(\'' + value.url + '\')">' + value.text + '<span class="linkHoverText">Click to launch</span></a><div class="linkDescription">' + value.description + '</div></li>');
				console.debug($('#hostLink' + index));

			// Hover in/out
			$('#' + elementId).hover(function(){
				// Mouse in
				$(this).find('.linkHoverText').css('display','inline');
				$(this).find('.linkDescription').slideDown({
					duration: 70,
					queue: false
				});
			},function(){
				// Mouse out
				$(this).find('.linkHoverText').css('display','none');
				$(this).find('.linkDescription').slideUp();
			});
		});
	}

### Initiating Recursive Labs Sessions

The in-page JavaScript makes requests to the Recursive Labs REST API to get host and guest links. This is accomplished in the _getHostLink_ and _getGuestLink_ functions. The _getHostLink_ function is shown below:

	function getHostLink(url){
		console.debug('Host link: ' + url);
		console.debug(apiUrl);
		$.ajax({
			crossDomain: true,
			data: {
				hostName: getParameterByName('chatUsername'),
				hostEmail: 'fakehost@aiuvhniaunakjsfhajkdfsh.com',
				guestName: 'Guest Agent',
				guestEmail: 'fakeguest@aiuvhniaunakjsfhajkdfsh.com',
				url: url,
				screenDomain: screenDomain
			},
			error: getHostLinkError,
			headers: {
				Authorization: authorizationHeader
			},
			method: 'GET',
			success: getHostLinkSuccess,
			url: apiUrl
		});
	}

When the request completes successfully, the appropriate link will be sent to the chat window and the other link will be opened in a new window. 

### Sending a Link to Chat

The _sendToChat_ function allows a message to be sent to the chat window. This uses jQuery to access the contents of the iframe, insert text into the chat textbox, and simulate a click on the send button. This is only possible because this page dynamically loaded the iframe contents and they are on the same domain. If the chat page is on a different domain or is loaded statically, the browser will prevent this page from accessing the contents of the iframe.

	function sendToChat(message) {
		$('#chatiframe').contents().find('#inputPanel').val(message);
        setTimeout(function() { $('#chatiframe').contents().find('#sendButton').click(); }, 500);
	}

## config.js

This file contains the configuration settings for the JavaScript in _chathost.html_. 

* **hostOptions** - This is an array of objects that represent links that will allow the customer to _host_ a session for the agent to view. 
  * **text** - The display name for the link
  * **description** - A message describing the contents at the URL. This message will be hidden until the customer hovers over the item.
  * **url** - The URL that will be used for the sharing session.

Example configuration:

	var hostOptions = [
			{
				"text": "Page 1",
				"description": "A page description",
				"url": "https://yoursite.com"
			},
			{
				"text": "Page 2",
				"description": "A description for another page",
				"url": "https://yoursite.com/another/page.html"
			}
		];

* **guestOptions** - This is an array of objects that represent links that will allow the customer to _view_ a session that is hosted by the agent. See the descriptions and example for _hostOptions_; the configuration is identical.
* **screenDomain** - The screen domain provided by Recursive Labs. This will be used in requests to the CWRecursive LabsMN REST API.
* **authorizationHeader** - The authorization token provided by Recursive Labs. This will be used as the value for the Authorization header in requests to the Recursive Labs REST API.
* **apiUrl** - The URL resource for the Recursive Labs API to create links. While this is configurable, the only valid value at the time of this writing is _http://m.clickwith.me/session/inviteToHost_

## landing.html

This just a page for testing a Recursive Labs session. Add the follwing script tag to any page to make it a valid target for a Recursive Labs session:

  <script type="text/javascript" src="https://assets.clickwith.me/clickwithmenow.js"></script>