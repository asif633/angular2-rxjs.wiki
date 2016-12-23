### Github user and repository search using Angular 2, Rxjs and Semantic Ui

### Simple implementation

+ `github-search.component.html` page. It has search field with output keyup event. It has also two more components to show the results `user-search` and `repo-search`
```
<div class="ui container" style="margin-top: 10px;">

    <h2 class="ui center aligned icon header">
        <i class="circular github icon"></i> Github Search
    </h2>
    <form class="ui form">
        <div class="ui search field">
            <div class="ui icon input">
                <input type="text" class="form-control" placeholder="Enter Github Username..." [(ngModel)]="username" name="username" (keyup)="searchUser()">
                <i class="search icon"></i>
            </div>
        </div>
    </form>
</div>

<div class="ui raised very padded text container segment" *ngIf="user" style="margin-bottom: 20px">
    <div class="ui two column tablet stackable grid container">
        <div class="column">
            <user-search [user]="user"></user-search>
        </div>
        <div class="column">
            <repo-search [repos]="repos"></repo-search>
        </div>
    </div>
</div>
```

+ The component file.

```
import { Component, OnInit } from '@angular/core';

import { GithubService } from './github.service';

@Component({
    moduleId: module.id.toString(),
    selector: 'github-search-simple',
    templateUrl: 'githubsearch.component.html'
})
export class GithubSearchComponent implements OnInit {
    user:any;
    repos:any[];
    username: string;

    constructor(private _githubservice: GithubService) { 
        this.user = false;
     }

    searchUser(){
        
        this._githubservice.updateUser(this.username);
        
        this._githubservice.getUser().subscribe(user => {
            this.user = user;
        });
        
        this._githubservice.getRepos().subscribe(repos => {
            this.repos = repos;
        });
    }

    ngOnInit() { 
     
    }
}
```

+ The service class
```
import { Injectable } from '@angular/core';
import { Http } from '@angular/http';

@Injectable()
export class GithubService {

    private username: string;
    private client_id = '';
    private client_secret = '';

    constructor(private _http:Http) {
        this.username = 'asif633';
     }

     getUser(){
        return this._http.get('http://api.github.com/users/'+this.username+'?client_id='+this.client_id+'&client_secret='+this.client_secret)
            .map(res => res.json());
    }
    
    getRepos(){
        return this._http.get('http://api.github.com/users/'+this.username+'/repos?client_id='+this.client_id+'&client_secret='+this.client_secret)
            .map(res => res.json());
    }
    
    updateUser(username:string){
        this.username = username;
    }

}
```
+ Now the two child components
```
import { Component, OnInit, Input } from '@angular/core';

import { Dimmers } from '../utils/dimmer';

@Component({
    moduleId: module.id.toString(),
    selector: 'user-search',
    templateUrl: 'user.component.html'
})
export class UserComponent implements OnInit {
    
    @Input() user: any;

    constructor() { }

    dimOnHover(){
         let dimmer = new Dimmers();
         dimmer.dimOnHover('.special.cards .image');
    }

    ngOnInit() {       
    }
}
```
and
```
import { Component, OnInit, Input } from '@angular/core';

@Component({
    moduleId: module.id.toString(),
    selector: 'repo-search',
    templateUrl: 'repo.component.html'
})
export class RepoComponent implements OnInit {
    
    @Input() repos: any[];
    
    constructor() { }

    ngOnInit() { }
}
```
+ The one thing to learn here in `@Input()` the value got from the parent and passes to the child components as `[user]="user"`.

+ Here the search will send data to github api for every key up event. Not so good implementation. So we sill introduce `debounceTime()` to throttle a little bit of time, `switchMap()` to cancel previous observable and `.distinctUntilChanged()`.





