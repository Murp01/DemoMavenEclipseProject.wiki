

### Assert a video plays automatically

```
	@Then("^the video hero banner will play automatically$")
	public void the_video_hero_banner_will_play_automatically() throws Throwable {
		//driver.findElement(By.id("seek5675")).getAttribute("value");
		if (driver.findElement(By.xpath("//span[@class='plyr__progress']/input[@class='plyr__progress--seek']")).getAttribute("value") != null){
			System.out.println("Video is playing");
		}
		else {
			System.out.println("Video does not play");
		}
	}
```