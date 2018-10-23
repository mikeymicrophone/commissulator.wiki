Follow Up Boss is a CRM that's focused on the workflows of real estate agents.  It ingests leads from email-based services that notify the agent when a renter clicks on one of their ads.  Those leads are tagged with relevant information, distributed to agents on the team, and can then be contacted with SMS, phone, email, and maybe more.

Our integration is currently focused on three areas.
1. Decorating clients with attributes gleaned from registration and lease paperwork
2. Accumulating contact information for landlords and local employers
3. Capture details of closed deals such that agents can accurately review their recent performance

A Follow Up Boss account can handle up to 25 agents (which they call users).  The API access to these accounts is afforded by a single token.  Commissulator also has some [[Watir technology]] that would log in as an agent, click on interfaces, fill out forms, and also scrape/collect some data.  This system is currently not in active use.  However, it operates by way of a series of encrypted credential stores.  In those cases, the credentials are stored on a per-agent basis.

Commissulator's integration points with Follow Up Boss are meant to fail gracefully if an account is not present in the credentials file.  If you are developing or testing a feature that relies on Follow Up Boss, you will need to have a credential.  The best way to get this, in most cases, will be to sign up for a free 14-day trial, and take the API token from that account.  You will not need to enter a credit card to do this.

To add agents to this account, you will send invitations to email addresses.  In order to get [[access to email addresses]] that can be used to receive these invites without exposing your inbox to additional Follow Up Boss integrations, I've set up accounts that can be used such as larry@babygitter.com.

When you do have multiple agents in Follow Up Boss, you will want to add their user ids to their agent records in Commissulator.  That will allow their registrants to be assigned to them, and their deals to be visible to them.