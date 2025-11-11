<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Social Media Post Generator</title>
    <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script src="https://cdn.tailwindcss.com"></script>
</head>
<body>
    <div id="root"></div>
    
    <script type="text/babel">
        const { useState } = React;
        
        // Lucide Icons as SVG components
        const Sparkles = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z" />
            </svg>
        );
        
        const Copy = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" />
            </svg>
        );
        
        const Download = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4" />
            </svg>
        );
        
        const Loader2 = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
                <animateTransform attributeName="transform" type="rotate" from="0 12 12" to="360 12 12" dur="1s" repeatCount="indefinite"/>
            </svg>
        );

        function SocialMediaGenerator() {
            const [topic, setTopic] = useState('');
            const [platform, setPlatform] = useState('instagram');
            const [tone, setTone] = useState('professional');
            const [generatedPost, setGeneratedPost] = useState('');
            const [loading, setLoading] = useState(false);
            const [error, setError] = useState('');

            const platforms = [
                { value: 'instagram', label: 'Instagram', limit: '2,200 characters' },
                { value: 'twitter', label: 'X (Twitter)', limit: '280 characters' },
                { value: 'facebook', label: 'Facebook', limit: 'No limit' },
                { value: 'linkedin', label: 'LinkedIn', limit: '3,000 characters' },
                { value: 'tiktok', label: 'TikTok', limit: '2,200 characters' }
            ];

            const tones = [
                { value: 'professional', label: 'Professional' },
                { value: 'casual', label: 'Casual' },
                { value: 'funny', label: 'Funny' },
                { value: 'inspiring', label: 'Inspiring' },
                { value: 'educational', label: 'Educational' }
            ];

            const generatePost = async () => {
                if (!topic.trim()) {
                    setError('Please enter a topic');
                    return;
                }

                setLoading(true);
                setError('');
                setGeneratedPost('');

                try {
                    const response = await fetch('https://api.anthropic.com/v1/messages', {
                        method: 'POST',
                        headers: {
                            'Content-Type': 'application/json',
                        },
                        body: JSON.stringify({
                            model: 'claude-sonnet-4-20250514',
                            max_tokens: 1000,
                            messages: [{
                                role: 'user',
                                content: `Create a social media post for ${platforms.find(p => p.value === platform)?.label} about the following topic: "${topic}". 
            
Tone to use: ${tones.find(t => t.value === tone)?.label}

Specific instructions for ${platform}:
${platform === 'twitter' ? '- Maximum 280 characters\n- Concise and impactful\n- Use 1-2 relevant hashtags' : ''}
${platform === 'instagram' ? '- Start with an engaging hook\n- Use relevant emojis\n- Include 5-10 popular hashtags at the end\n- Ideal length: 150-300 words' : ''}
${platform === 'linkedin' ? '- Professional and thoughtful tone\n- Start with an interesting question or statistic\n- Share value or insights\n- 3-5 professional hashtags' : ''}
${platform === 'facebook' ? '- Conversational and engaging\n- Ask a question to the audience\n- Encourage comments\n- 2-3 hashtags' : ''}
${platform === 'tiktok' ? '- Catchy from the start\n- Use emojis and trending language\n- Include a call-to-action\n- 5-8 popular hashtags' : ''}

Respond ONLY with the post text, no introduction or explanation.`
                            }]
                        })
                    });

                    const data = await response.json();
                    
                    if (data.content && data.content[0] && data.content[0].text) {
                        setGeneratedPost(data.content[0].text);
                    } else {
                        setError('Error generating post');
                    }
                } catch (err) {
                    setError('An error occurred. Please try again.');
                    console.error(err);
                } finally {
                    setLoading(false);
                }
            };

            const copyToClipboard = () => {
                navigator.clipboard.writeText(generatedPost);
                alert('Post copied to clipboard!');
            };

            const downloadPost = () => {
                const element = document.createElement('a');
                const file = new Blob([generatedPost], { type: 'text/plain' });
                element.href = URL.createObjectURL(file);
                element.download = `post-${platform}-${Date.now()}.txt`;
                document.body.appendChild(element);
                element.click();
                document.body.removeChild(element);
            };

            return (
                <div className="min-h-screen bg-gradient-to-br from-purple-50 via-pink-50 to-blue-50 p-6">
                    <div className="max-w-4xl mx-auto">
                        <div className="text-center mb-8">
                            <div className="flex items-center justify-center gap-2 mb-3">
                                <Sparkles className="w-8 h-8 text-purple-600" />
                                <h1 className="text-4xl font-bold bg-gradient-to-r from-purple-600 to-pink-600 bg-clip-text text-transparent">
                                    AI Social Media Post Generator
                                </h1>
                            </div>
                            <p className="text-gray-600">Create engaging posts in seconds ✨</p>
                        </div>

                        <div className="bg-white rounded-2xl shadow-xl p-8 mb-6">
                            <div className="mb-6">
                                <label className="block text-sm font-semibold text-gray-700 mb-2">
                                    Post Topic 💡
                                </label>
                                <textarea
                                    value={topic}
                                    onChange={(e) => setTopic(e.target.value)}
                                    placeholder="Ex: Launching my new handmade product, tips for entrepreneurs, healthy recipe..."
                                    className="w-full px-4 py-3 border-2 border-gray-200 rounded-lg focus:border-purple-500 focus:outline-none resize-none"
                                    rows="3"
                                />
                            </div>

                            <div className="mb-6">
                                <label className="block text-sm font-semibold text-gray-700 mb-2">
                                    Platform 📱
                                </label>
                                <div className="grid grid-cols-2 md:grid-cols-5 gap-3">
                                    {platforms.map((p) => (
                                        <button
                                            key={p.value}
                                            onClick={() => setPlatform(p.value)}
                                            className={`px-4 py-3 rounded-lg font-medium transition-all ${
                                                platform === p.value
                                                    ? 'bg-purple-600 text-white shadow-lg scale-105'
                                                    : 'bg-gray-100 text-gray-700 hover:bg-gray-200'
                                            }`}
                                        >
                                            {p.label}
                                        </button>
                                    ))}
                                </div>
                                <p className="text-xs text-gray-500 mt-2">
                                    {platforms.find(p => p.value === platform)?.limit}
                                </p>
                            </div>

                            <div className="mb-6">
                                <label className="block text-sm font-semibold text-gray-700 mb-2">
                                    Tone 🎭
                                </label>
                                <div className="grid grid-cols-2 md:grid-cols-5 gap-3">
                                    {tones.map((t) => (
                                        <button
                                            key={t.value}
                                            onClick={() => setTone(t.value)}
                                            className={`px-4 py-3 rounded-lg font-medium transition-all ${
                                                tone === t.value
                                                    ? 'bg-pink-600 text-white shadow-lg scale-105'
                                                    : 'bg-gray-100 text-gray-700 hover:bg-gray-200'
                                            }`}
                                        >
                                            {t.label}
                                        </button>
                                    ))}
                                </div>
                            </div>

                            <button
                                onClick={generatePost}
                                disabled={loading}
                                className="w-full bg-gradient-to-r from-purple-600 to-pink-600 text-white py-4 rounded-lg font-bold text-lg hover:from-purple-700 hover:to-pink-700 transition-all shadow-lg hover:shadow-xl disabled:opacity-50 disabled:cursor-not-allowed flex items-center justify-center gap-2"
                            >
                                {loading ? (
                                    <>
                                        <Loader2 className="w-5 h-5 animate-spin" />
                                        Generating...
                                    </>
                                ) : (
                                    <>
                                        <Sparkles className="w-5 h-5" />
                                        Generate My Post
                                    </>
                                )}
                            </button>

                            {error && (
                                <div className="mt-4 p-4 bg-red-50 border border-red-200 rounded-lg text-red-700">
                                    {error}
                                </div>
                            )}
                        </div>

                        {generatedPost && (
                            <div className="bg-white rounded-2xl shadow-xl p-8">
                                <div className="flex items-center justify-between mb-4">
                                    <h2 className="text-2xl font-bold text-gray-800">Your Post 🎉</h2>
                                    <div className="flex gap-2">
                                        <button
                                            onClick={copyToClipboard}
                                            className="flex items-center gap-2 px-4 py-2 bg-purple-100 text-purple-700 rounded-lg hover:bg-purple-200 transition-all"
                                        >
                                            <Copy className="w-4 h-4" />
                                            Copy
                                        </button>
                                        <button
                                            onClick={downloadPost}
                                            className="flex items-center gap-2 px-4 py-2 bg-pink-100 text-pink-700 rounded-lg hover:bg-pink-200 transition-all"
                                        >
                                            <Download className="w-4 h-4" />
                                            Download
                                        </button>
                                    </div>
                                </div>
                                <div className="bg-gray-50 p-6 rounded-lg border-2 border-gray-200">
                                    <p className="text-gray-800 whitespace-pre-wrap leading-relaxed">
                                        {generatedPost}
                                    </p>
                                </div>
                                <div className="mt-4 text-sm text-gray-500 text-center">
                                    Character count: {generatedPost.length}
                                </div>
                            </div>
                        )}

                        <div className="text-center mt-8 text-gray-600">
                            <p className="text-sm">
                                💜 Powered by Claude AI
                            </p>
                        </div>
                    </div>
                </div>
            );
        }

        ReactDOM.render(<SocialMediaGenerator />, document.getElementById('root'));
    </script>
</body>
</html>
