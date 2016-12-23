### Adding Semantic UI in Angular 2 app

+ First download the semantic ui zip file. Unzip into the project main folder.
+ Add the required code in `angular-cli.json` file.
```
"styles": [
        "styles.css",
          "../node_modules/font-awesome/css/font-awesome.min.css",
          "../semantic/semantic.min.css",
          "../semantic/components/dimmer.min.css"
      ],
      "scripts": [
        "../node_modules/jquery/dist/jquery.min.js",
        "../semantic/semantic.min.js",
        "../semantic/components/dimmer.min.js"
      ],
```
+ The semantic ui is totally component based. So you can add individual components separately.
+ For using dimming, transition etc. you need to call jquery methods. Dimming example is shown below.
```
declare var $:any;
export class Dimmers {
 
    dimOnHover(param: string){
        $(param).dimmer({
              on: 'hover'
            });
    }
}
```

+ Inside html
```
<div class="ui special cards" *ngIf="user">
  <div class="card">
    <div class="blurring dimmable image">
      <div class="ui dimmer">
        <div class="content">
          <div class="center">
            <a class="ui inverted button" target="_blank" href="{{user.html_url}}">View Profile</a>
          </div>
        </div>
      </div>
      <img class="img-thumbnail" src="{{user.avatar_url}}" (mouseover)='dimOnHover()'>
    </div>
   </div>
</div>
```
+ In the component
```
dimOnHover(){
         let dimmer = new Dimmers();
         dimmer.dimOnHover('.special.cards .image');
    }
```
We will implement other transitions later.
