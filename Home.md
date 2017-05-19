# TA-UserWatchlist

User Watchlist App for Splunk

This app provides a standalone user watchlist. It can be used to enrich other lookups, such as identities in Enterprise Security. The front-end for the app is the "User Watchlist Editor" dashboard, which is written _entirely_ in standard SimpleXML and SPL. For this reason, the SPL it uses to implement the add/update/delete actions all in one search is utterly epic. This demonstrates the sheer power of the built-in capabilities that core Splunk provides, but if anyone in the community would like to improve it using JS, please be my guest.

---

### OVERVIEW

- Release notes
- Support and resources

### INSTALLATION AND CONFIGURATION

- Requirements
- Installation
- Configuration

### USAGE

- Integration with identities and other lookups
- Recovering a user_watchlist

---

### OVERVIEW

#### Release notes

##### About this release

Version 0.1.* of TA-UserWatchlist is compatible with:

| Splunk Enterprise versions | 6.4+ |
| --- | --- |
| Platforms | Platform independent |
| Lookup file changes | None |

##### Fixed issues

Version 0.1.0 of TA-UserWatchlist fixes the following issues:

- None

##### Known issues

- None

#### Support and resources

Please post questions at <https://answers.splunk.com>, however this app is provided as is with no warranty, implied or otherwise; please see the LICENSE document for more information. Feedback about possible improvements and good news stories of how this app has helped your organisation are most welcome.

## INSTALLATION AND CONFIGURATION

### Requirements

#### Hardware requirements

- None

#### Software requirements

To function properly, TA-UserWatchlist requires the following software:

- Splunk Enterprise 6.4+

### Installation

Simply install this app on your search head/s and restart Splunk.

### Configuration

No configuration is strictly-speaking necessary, however there are customisations below that may be desirable.

#### Summary Indexing

By default the app will summary index changes to the watchlist in the 'summary' index with the sourcetype 'stash'. This can be changed by going to the 'App' menu -> 'Manage Apps' -> 'Set up' (next to 'TA-UserWatchlist' - on the right-hand side).

#### Reasons

The watchlist has a list of 'reasons' why a user is placed on the watchlist. The default list is based upon NIST/FIRST incident taxonomies (merged and adapted to suit a user watchlist, rather than incident categorisation). These 'reasons' can be changed to suit your needs by modifying: TA-UserWatchlist/lookups/user_watchlist_reasons.csv

#### Add User Watchlist Editor to Enterprise Security menu

To add the "User Watchlist Editor" dashboard to the Enterprise Security menu, click 'Configure' -> 'General' -> 'Navigation', then drag "User Watchlist Editor" from the 'Unused Reports' list on the left-hand side to the location desired in the menu.

## Usage

The "User Watchlist Editor" dashboard (available from the 'Dashboards' tab in most apps) provides instructions on usage.

Some notes on design with respect to usage:

- The 'reference' field is intended to be used for ticket numbers from third-party systems such as: an incident identifier, task number, etc.
- The intention of providing a 'delete' action is to make it easy to remove entries added in error. The 'delete' action can be used to remove old entries, but the app author recommends retaining them in the watchlist and setting the 'end' time of entries to reflect their current status.

### Integration with identities and other lookups

Here's an example of how the user_watchlist can be used to enrich another lookup (an Enterprise Security identity source in this case):

    ...
    | lookup user_watchlist _key AS identity OUTPUT end AS watchlist_end
    | eval watchlist=if(isnotnull(watchlist_end),if(watchlist_end>now(),"true",null()),null())
    | fields - watchlist_end

### Recovering a user_watchlist

If the user_watchlist lookup needs to be rebuilt (due to mongodb corruption, human-error, etc), the following command can be used to rebuild its contents from the summary index^:

    index=`user_watchlist_index` source="user_watchlist" sourcetype=`user_watchlist_sourcetype`
    | dedup user | table user creator editor created updated start end reference reason comment
    | rename user AS _key | outputlookup user_watchlist

Be sure to select a time period for the search back far enough that all the entries you need will be captured - if in doubt "All Time" is fine due to the indexed fields used in the base search.

^ Although this technique works, it makes several assumptions (the user_watchlist_index and user_watchlist_sourcetype haven't changed; the events haven't rolled to frozen; summary indexing was working correctly in the first instance) and so should be used as a last resort.