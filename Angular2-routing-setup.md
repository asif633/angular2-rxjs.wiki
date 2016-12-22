### Create the `app.routing.ts` file in `app` folder.

```
import { RouterModule, Routes } from '@angular/router';

import { GithubSearchComponent } from './githubsearch/githubsearch.component';
import { YoutubeSearchComponent } from './youtubesearch/youtubesearch.component';
import { HomeComponent } from './home.component';

const APP_ROUTES: Routes = [
  {path: 'youtube-search', component: YoutubeSearchComponent},
  {path: 'github-search', component: GithubSearchComponent},
  {path: '', component: HomeComponent}
];

export const routing = RouterModule.forRoot(APP_ROUTES);
```

### `HomeComponent` is actually the default home page, it is not going to be bootstrapped in `app.module.ts`.

### Below is the `AppComponent` code `<router-outlet>` element should be mentioned.

```
<sm-menu title="Angular2" class="inverted teal">
    <a [routerLink]="['/']" sm-item>Home</a>
    <a routerLinkActive="active" [routerLink]="['/youtube-search']" sm-item>Youtube Search</a>
    <a routerLinkActive="active" [routerLink]="['/github-search']" sm-item>Github Search</a>
</sm-menu>
<router-outlet></router-outlet>
```

### And the `app.module.ts` will have `routing` import.
```
@NgModule({
  declarations: [
    AppComponent,
    HomeComponent
  ],
  imports: [
    BrowserModule,
    FormsModule,
    HttpModule,
    ReactiveFormsModule,
    NgSemanticModule,
    routing // routing import
  ],
  providers: [],
  bootstrap: [AppComponent] // AppComponent is bootstrapped
})
```

More on custom child routing will be discussed.