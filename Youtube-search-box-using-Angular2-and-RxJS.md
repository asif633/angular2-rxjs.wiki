## Developing youtube search using angular2 and Rxjs

```
this.results$ = this.searchForm.controls.search.valueChanges
             .debounceTime(500)
             .switchMap(query => this._http.get(`${API_URL}?q=${query}&key=${API_KEY}&part=snippet`))
             .map(res => res.json())
             .map(res => res.items);
```
+ Debounce time is used to throttle the search i.e wait a while before sending request to server, saving us from too many server requests.
+ switch map is used to cancel out the previous observable thus saving us to clear browser memory. 