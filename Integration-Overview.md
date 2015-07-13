# Table of Contents
* [Integration Overview](#integration-overview)
  * [Description](#description)
  * [Customer Experience](#customer-experience)
    * [Web Chat](#web-chat)
    * [All Other Media Types](#all-other-media-types)
  * [Agent Experience](#agent-experience)
* [Customer Requirements](#customer-requirements)
* [Agent Requirements](#agent-requirements)

# Integration Overview

## Description

The Recursive Labs integration adds the ability to start a Recursive Labs session for any interaction. The agent is able to use a button in their client to either initiate a host or view session, and customers connecting via web chat can do the same.

## Customer Experience

### Web Chat

For customers connecting to the contact center via web chat, they will be presented with a list of links to be able to start a screen share with an agent. There are seperate lists for showing an agent (customer hosts the session) and getting a guided tour (agent hosts the session). The customer can hover over any of the links to get an extended description of the contents of the page. When a customer initiates a session, their link will be opened in a new tab in their browser and the agent's link will be automatically inserted into the chat.

[[img/chat1.png]]

### All Other Media Types

For non-chat media types, the customer will not have an interface to start sessions. If they would like to participate in a session with the agent, the agent must initiate the session and then deliver the link to the customer via appropriate means (email, SMS, etc.). The customer will then open that link on a computer or mobile device to join the session.

## Agent Experience

The agent has a button in their client (.NET or Interaction Desktop) that allows them to start Recursive Labs sessions for either the agent or customer to host. The agent's link will be automatically opened in their default browser. For chat interactions, the customer's link will be sent in the chat automatically. For non-chat interactions, the agent must send the link to the customer via appropriate means (email, SMS, etc.). 

[[img/addin5.png]]

# Customer Requirements

The customer side is all JavaScript-based and does not require any downloads. Any modern browser with full JavaScript support will work.

# Agent Requirements

* Interaction Client .NET Edition or Interaction Desktop
* CIC 4.0 2015 R2 or later (addin can be backported if rebuilt for earlier version)
* .NET 4.5
* Modern web browser with full JavaScript support