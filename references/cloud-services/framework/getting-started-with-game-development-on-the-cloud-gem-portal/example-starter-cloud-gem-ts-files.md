# Getting Started With Game Development On The Cloud Gem Portal: Example Starter Cloud Gem .ts Files

<a id="source-example-starter-cloud-gem-ts-files"></a>

The example `.ts` files below are for the Message of the Day Cloud Gem.

```
// cloudgemmessageoftheday.module.ts
import { GemModule } from 'app/view/game/module/cloudgems/gem.module';
import { MessageOfTheDayIndexComponent, MessageOfTheDayThumbnailComponent } from './index'
import { GameSharedModule } from 'app/view/game/module/shared/shared.module'
import { NgModule } from '@angular/core';
 
/*
*  The Cloud Gem Angular 2 NgModule defines context for the cloud gem
*/
@NgModule({
    imports: [
        GameSharedModule,
        GemModule
    ],
    declarations: [
        MessageOfTheDayIndexComponent,
        MessageOfTheDayThumbnailComponent
    ],
    providers: [
 
    ],
    bootstrap: [MessageOfTheDayThumbnailComponent, MessageOfTheDayIndexComponent]
})
export class CloudGemMessageOfTheDayModule { }
```

```
// cloudgemmessageoftheday.ts
import { CloudGemMessageOfTheDayModule } from './index'
import { NgModule } from '@angular/core';
 
/*
*  Entry point for the cloud gem factory
*/
export function definition(context: any): NgModule {
    return CloudGemMessageOfTheDayModule;
}
```

```
// index.component.ts
import { Input, Component } from '@angular/core';
import { AbstractCloudGemIndexComponent } from 'app/view/game/module/cloudgems/class/index';
  
@Component({
    selector: 'message-of-the-day-index',
    template: `Welcome to the message of the day index page`
    // OR you can use a templateUrl: 'external/cloudgemmessageoftheday/index.component.html'
})
export class MessageOfTheDayIndexComponent extends AbstractCloudGemIndexComponent {
    @Input() context: any;  //REQUIRED
  
    constructor() {
        super()
    }
  
    //Your component controller code
}
```


Prerequisites: [owning Getting Started With Game Development On The Cloud Gem Portal context](setting-up-your-environment.md), [coupled procedure, setup or caveats 314–397](whole-thumbnail-component-and-export-barrel.md), [Starter Cloud Gem file roles and module layout](using-the-task-runner-explorer-optional.md).
