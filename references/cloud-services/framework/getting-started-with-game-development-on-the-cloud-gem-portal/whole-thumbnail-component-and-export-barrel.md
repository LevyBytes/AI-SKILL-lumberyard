# Getting Started With Game Development On The Cloud Gem Portal: Whole thumbnail component and export barrel



```
// thumbnail.component.ts (without a REST API handler)
import { AbstractCloudGemThumbnailComponent, TackableStatus, TackableMeasure, Measurable } from 'app/view/game/module/cloudgems/class/index';
import { Component, Input, OnInit } from '@angular/core'
import { Observable } from 'rxjs/rx'

@Component({
    selector: 'cloudgemmessageoftheday-thumbnail',
    template: `
    <thumbnail-gem
        [title]="displayName"
        [cost]="'High'"
        [srcIcon]="srcIcon"
        [metric]="metric"
        [state]="state"
        >
    </thumbnail-gem>`
})
export class MessageOfTheDayThumbnailComponent implements AbstractCloudGemThumbnailComponent{
    @Input() context: any
    @Input() displayName: string = "Your first Cloud Gem";
    @Input() srcIcon: string = "https://m.media-amazon.com/images/G/01/cloudcanvas/images/message_of_the_day._V536715120_.png";

public state: TackableStatus = new TackableStatus();
    public metric: TackableMeasure = new TackableMeasure();

constructor() {
        super()
    }

ngOnInit() {
        this.report(this.metric)
        this.assign(this.state)
    }

public report(metric: Measurable) {
        metric.name = "My Metric";
        metric.value = "1million!";

new Observable<any>(observer => {
            setTimeout(() => {
                observer.next({
                    value: '100,000,000'
                });
            }, 3000);

setTimeout(() => {
                observer.complete();
            }, 1000);
        }).subscribe(response => {
            metric.value = response.value;
        })
    }

public assign(status: TackableStatus) {
        status.label = "My Status";
        status.styleType = "Enabled";

new Observable<any>(observer => {
            setTimeout(() => {
                observer.next({
                    status: 'Online'
                });
            }, 3000);

setTimeout(() => {
                observer.complete();
            }, 1000);
        }).subscribe(response => {
            status.label = response.status;
            status.styleType = response.status;
        })
    }

}
```

```
// index.ts (export barrel)
export * from './thumbnail.component'
export * from './index.component'
export * from './cloudgemmessageoftheday.module
```


Prerequisites: [owning Getting Started With Game Development On The Cloud Gem Portal context](setting-up-your-environment.md), [coupled procedure, setup or caveats 249–313](example-starter-cloud-gem-ts-files.md), [Starter Cloud Gem file roles and module layout](using-the-task-runner-explorer-optional.md).
