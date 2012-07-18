What is M.H.L.P?

M.H.L.P stands for Model, Helper, Library, Partial.

## Model
Your theme may require data from other services in your tempaltes, possibly even custom queries agains the database. Rather than handling this inline or modifying the core models you can load models in your themes.

A really good example of a tempalte model might be API interactions.
``
class git_model {
	
	// https://api.github.com/repos/:user/:repo/downloads/:id
	public function download()
	{
		if ( !defined( 'CHECK_TIMEOUT') ) define( 'CHECK_TIMEOUT', 5 );
		$scc = stream_context_create( array( 'http' => array( 'timeout' => CHECK_TIMEOUT ) ) );

		$git_downloads = file_get_contents( 'http://api.tentaclecms.com/version/', 0, $scc );

		$git_downloads = json_decode( $git_downloads );
		
		return $git_downloads;
	}
}
``

**You can call your modle like this**
$git = theme::model('git');

$download = $git->download();

## Helper

## Library

## Partial