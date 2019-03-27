# Goals

## Must Haves

* Connect to Meetup API
  * [Get API key](https://secure.meetup.com/meetup_api/key/) - required for 1st party applications
  * [Pull data with signed API call](https://www.meetup.com/meetup_api/auth/#keysign)
  * [Enable OAuth](https://secure.meetup.com/meetup_api/oauth_consumers/) - only required for 3rd party applications that take actions on behalf of other users
* Pull metadata on groups: provide list of cities/locations and get back the following:
  * \# of groups in each category
  * \# of members (might set a cutoff)
  * \# of people attending past meetups
  * \# of people scheduled to attend future meetups
  * frequency of past & future meetups (might need to set a cutoff)
  * longevity of group
* Restrict groups to certain categories
  * [APIT Console](https://secure.meetup.com/meetup_api/console/?path=/find/groups): `https://api.meetup.com/find/groups?&sign=true&photo-host=public&category=34&page=20`
* Data analysis:
  * Provide a Meetup score for the city based on combination of personal factors
* Data visualization of above factors

# Resources

* [DataCamp tutorial](https://www.datacamp.com/community/tutorials/meetup-api-data-json) - pulling one group at a time
* [Meetup documentation](https://www.meetup.com/meetup_api/docs/find/groups/) - how to find groups based on location/activity/etc data
* [Postman](https://www.getpostman.com/) - API solutions
* Meetup API example projects
  * [API OAuth1 example](https://github.com/rdohms/meetup-api-client#usage)
  * [Unfinished?](https://github.com/Peer-Lab/mk42) - Python
  * [SparkStream of RSVP's](https://github.com/gautham20/SparkStream-for-meetup)
  * [kakfa-python, lots of oauth stuff](https://github.com/dpkp/kafka-python) - linked from above repo
  * [Get info for 1 group from Meetup](https://github.com/pythonkc/pythonkc-meetups) - Python, old
  * [GitHub Python search](https://github.com/search?l=Python&q=meetup.com&type=Repositories)