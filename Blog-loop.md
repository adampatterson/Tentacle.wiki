```
<? foreach ($data as $post): $user_meta = $user->get_meta ( $post->author ); ?>
	<div class="blog-article">
		<h2 class="title"><a href="<?= BASE_URL.$post->uri ?>"><?= $post->title?></a></h2>
		<small>Posted in: 
			<? foreach( $relations = $category->get_relations( $post->id ) as $relation ): ?>
				 <a href="#<?=$relation->slug ?>"><?= $relation->name ?></a>
			<? endforeach; ?>
		</small>
		<?= render_content( $post->content );?>
		<small>Created by: <?= $user_meta->first_name;?> <?= $user_meta->last_name;?></small>
	</div>
<? endforeach;?>
```