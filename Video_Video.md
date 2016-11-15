# Video.Video (type)

## Purpose and Remarks

I have an established pattern for init/quit and create/destroy function pairs, which I had the idea to use the IDisposable interface to ensure that the "quit" or "destroy" gets called when disposing.

I may wind up regretting this.

## Constructor and Usage

```
use video = new Video.Video("driver-name")
```

## Notes

I really haven't done testing of this type.