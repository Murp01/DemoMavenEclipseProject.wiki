

### Assert a video plays automatically

```
	public void the_video_hero_banner_will_play_automatically() throws Throwable {
		
		if (driver.findElement(By.xpath("//span[@class='plyr__progress']/input[@class='plyr__progress--seek']")).getAttribute("value") != null){
			System.out.println("Video is playing");
		}
		else {
			System.out.println("Video does not play");
		}
	}
```

A better way of doing this is using an assertion that will fail the run if the condition is not met

```
	public void the_video_hero_banner_will_play_automatically() throws Throwable {		
		Assert.assertTrue(driver.findElement(By.xpath("//span[@class='plyr__progress']/input[@class='plyr__progress--seek']")).getAttribute("value") == null);
	}
```