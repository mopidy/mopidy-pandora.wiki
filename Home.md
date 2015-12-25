Welcome to the mopidy-pandora wiki!

# Things to do:

- [ ] Add double-click events for pause/stop and stop/stop
- [ ] Use stop/stop double-click event to remove stations from profile
- [ ] PEP8 formatting: wrap text to 72 lines (rest to 79)?
- [ ] Implement py2/3 cheat sheet http://python-future.org/compatible_idioms.html#
- [x] Add ```__future__``` imports for 3.0
- [x] Raise exception instead of returning ```None```
- [x] Mark quickmix stations with '*'. Add event to add / remove quickmix flag?
- [x] Implement ```__repr__``` for URI classes
- [ ] Add Python 3 support + testing
- [x] Remove incorrect calls of ```any()```
- [ ] Add search functionality
- [x] Add last.fm scrobbling
- [x] Enhance `auto_repeat` functionality to also cater for song skip on first track.
- [x] Implement browsing of genre stations
- [ ] Implement gapless playback
- [x] Implement dynamic tracklists in Mopidy
- [x] Add ad token support
- [x] Merge with latest Mopidy extension cookiecutter template
- [x] Add test cases for experimental ratings functionality
- [x] Update usage information to refer to thumbs support, remove references to 'hack'
- [x] Add warning code to `noqa` comment
- [ ] Remove nested 'with' statements in tests: see `def test_on_start_handles_request_exception(config, caplog):
`
- [x] Check usage of `high_quality` parameter in test cases
- [x] Replace request raising test methods with decorator or `method, **data`